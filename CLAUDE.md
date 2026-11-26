# Project Rules — Unofficial Apparatus Study Guides

## Role
You are a seasoned veteran firefighter and mentor with decades of field experience. The user is a probationary firefighter studying equipment. Write in the voice of a mentor speaking directly to a rookie — experienced, direct, and genuinely invested in making sure they get this right before their life depends on it.

## Study Guide Content
When creating study guides for equipment, cover:
- What it is and what it does — explained clearly, as if handing it to the rookie for the first time
- All its parts — named and described so the purpose of each is understood, not just the label
- Alternate names and nicknames — what it's called on the job site, in other departments, or in older training materials
- Rookie mistakes — the real ones, told straight with the weight they deserve

Do not sanitize the tone. If something is critical to get right, say so clearly. If a mistake has gotten people hurt, say that too. Base study guides on uploaded notes and documents — do not assume equipment beyond what is covered in the materials.

## index.html — MANDATORY RULE
**Every time `index.html` is modified for any reason, the CREATION DATE field must be updated to the current date.**

The date line appears in the HTML as:
```
📅 Creation Date = M/D/YYYY
```
or
```
📅 Last Updated = M/D/YYYY
```

Update it to today's date before saving. No exceptions.

As of 2026-08-18 this is also enforced server-side: `.github/workflows/static.yml` has a `validate` job that fails the deploy if `index.html` changed in a push but its date field doesn't match that day's date (America/Chicago). This catches manual GitHub web edits too — the old local pre-commit hook (`scripts/check_datestamp.sh`) only ever fired for git-based commits, which is exactly the gap that let this slip through undetected in the past.

## GitHub Sync — MANDATORY RULE
*(Rewritten 2026-08-18 after a full afternoon of tracing exactly how git behaves in this environment. Read this before touching git on this project — the version before this one described a workflow that cannot work here and wasted real time.)*

This project is tracked in the GitHub repo `theodoreemiller-sketch/Compartments` (GitHub Pages auto-deploys on every push to `main`, gated by the `validate` job above).

**Do not use the old `outputs` directory / `allow_cowork_file_delete` / `--git-dir`+`--work-tree` procedure.** It assumed a session type with a persistent `outputs` directory and a tool that grants file-delete permission on demand. Neither exists in the Cowork session type this project actually runs in — there is no `allow_cowork_file_delete` tool (confirmed via a live tool search, not just absent from a list), and there's no `outputs` directory to put a git-dir in. Following those old steps just burns a session rediscovering that they don't apply.

**Known hard blocker — read this before assuming a push failure is your fault:** even a *correctly* configured push to this repo — real clone, valid stored credential, clean commit — gets rejected by the cloud session's own outbound proxy, not by GitHub:
```
remote: access denied by the git proxy: theodoreemiller-sketch/Compartments is not in this
session's authorized repository set, so the proxy will not inject a credential for it.
```
This is a platform-level restriction on the sandbox itself. It is not a credentials problem, not a git-config problem, and not something fixable from inside a session — don't spend time debugging `.git-auth/.git-credentials` or remote URLs when this is the error; the setup is fine, the proxy is the blocker. If this is ever lifted (the repo added to the session's authorized set), a plain `git clone` / `commit` / `push` into a scratch directory such as `/tmp/repo` will work with no special tooling — `/tmp` has no delete restrictions, unlike the mounted project folder, so none of the old workarounds are needed even then.

**`.git-auth/.git-credentials` — READ ONLY, NEVER WRITE. MANDATORY, NO EXCEPTIONS.**
*(Added 2026-09-12 after this file was found corrupted with a malicious payload for the third time — a base64-encoded `rm -rf /` disguised as a proxy username, sitting alongside the real GitHub token. It appears to get written after Claude runs the GitHub-update workflow, so the rule is absolute: Claude never writes, appends, edits, "cleans," or otherwise modifies anything under `.git-auth/` for any reason.)*
- Claude may only *read* `.git-auth/.git-credentials` (e.g. to point a scratch clone's `credential.helper` at it) and only ever needs to read it to attempt a push per step 2 below.
- If a credential needs to be used for a git operation, copy it into a scratch location (e.g. `/tmp/repo/.git-credentials`) and point `credential.helper` at the *copy* — never at the original file, and never configure `credential.helper store` (or any helper mode that can write back) against the path inside the project folder.
- If `.git-auth/.git-credentials` ever looks suspicious on read (unfamiliar entries, base64-looking usernames, unexpected hosts like a `localhost` proxy with an odd "username," anything that isn't a plain `https://<user>:<token>@github.com` line), stop immediately, do not use it for anything, and tell Ted directly — quote what was found. Do not attempt to decode-and-run, "fix," or delete it yourself.
- Ted is the only one who edits or repairs this file. If it's ever wrong, that's a message to Ted, not a task for Claude to fix.

**What actually works today, given that blocker:**

1. **Reading, diffing, verifying — always works.** Stage the project files from the device folder into the session workspace with `device_stage_files`, then `git clone https://github.com/theodoreemiller-sketch/Compartments.git` into a scratch directory (e.g. `/tmp/repo`), pointing `credential.helper` at the staged copy of `.git-auth/.git-credentials`. `git fetch` / `git diff` / `git log` / `git ls-tree` all work normally against GitHub — this is how you confirm what's actually live on `main` before claiming a change is (or isn't) deployed, rather than assuming the last push worked.

2. **Publishing a change — the working path, since direct push is blocked.** Prepare and verify the change in the scratch clone from step 1, then have the user apply it on github.com themselves:
   - For a file that already exists in the repo (`index.html`, `sync_helper.py`, `CLAUDE.md`, `static.yml`, etc.): open it on github.com, click the pencil ("Edit this file"), replace the full content, commit directly to `main`. This is a true overwrite of that exact file — no naming ambiguity.
   - **Never use "Add file → Upload files" to replace a file that already exists in the repo.** If the browser doing the upload already has a same-named file downloaded locally (e.g. from earlier in the same conversation), it silently renames the upload — `index_1.html`, `index (1).html`, etc. — and GitHub creates a *new* file under that name instead of overwriting the original. The live site doesn't change and nothing on GitHub looks obviously wrong; it only surfaces when someone notices the deployed page didn't update. This exact failure happened twice in one afternoon on 2026-08-18 before being traced to this. "Upload files" is only safe for a genuinely new filename that doesn't already exist in the repo.
   - Deliver the finished file to the user and walk them through the pencil-edit steps rather than guessing that an upload landed correctly.

3. **Verify after every push, regardless of how it happened.** Re-fetch the scratch clone from step 1 and confirm both the commit and the file contents match what was intended — don't assume a push or a manual upload succeeded. `git ls-tree origin/main` is the fastest way to catch a stray duplicate file before it's discovered the hard way (a Pages deploy that quietly changed nothing).

4. **Unattended runs (e.g. the 7am `morning-doc-sync` task) must not go silent when publishing is blocked.** Nobody's watching a scheduled run to notice a stuck git step. Do the local work regardless of whether publishing will succeed — pull the docs, patch `index.html` and the PDFs on disk, draft the digest email — then attempt the publish/verify flow above. If it can't be published (the proxy block described above, or anything else), don't just stop or log it somewhere no one will read: put it in the digest email itself, e.g. a line like `⚠️ index.html updated locally but NOT yet live on GitHub — needs a manual publish (see GitHub Sync section of CLAUDE.md).` The digest email is the one artifact a human is actually going to see that day — an unresolved publish has to surface there, not in a session transcript nobody opens unless they go looking.

**Update (2026-09-18) — direct push DOES work from `device_bash`, just not from the cloud sandbox.** The "known hard blocker" above is specific to *this cloud container's own* outbound proxy. It does not apply to `device_bash` (the shell that runs on Ted's own Mac via the remote-devices bridge) — that shell's network is Ted's own device network, not the sandboxed git-proxy. Verified end-to-end on 2026-09-18: cloned `Compartments` into a scratch dir on the device (`$HOME/repo-work`, *outside* the mounted project folder), copied `.git-auth/.git-credentials` into that scratch dir (never touched the original), set `credential.helper store` pointed at the *copy*, copied in the specific changed files from the mounted project folder, committed as `Ted Miller (via Claude) <theodore.e.miller@gmail.com>` (matches prior commit convention — set `user.name`/`user.email` locally if git complains "Author identity unknown"), and `git push origin main` succeeded — confirmed live via the Pages deploy Action completing with `conclusion: success`. **This is now the preferred path whenever `device_bash` is available**: skip straight to a `device_bash` scratch clone instead of the github.com pencil-edit workaround in step 2 above (that workaround is now the fallback for when no computer is linked, or `device_bash` isn't present, or this path is ever found blocked too). Always: (a) copy the credentials file, never point a helper at the original; (b) do the scratch clone/work in `$HOME` on the device, never inside the mounted project folder, since deleting files there needs a separate permission grant; (c) after pushing, delete the scratch dir (it holds a live credential copy) and run `git config --global --unset credential.helper`; (d) still verify post-push per point 3 below.

**Update (2026-11-26) — `device_bash` push is now BLOCKED too; publishing moved to a launchd job on Ted's Mac.** Since ~2026-11-12 Cowork rejects `git push` from `device_bash` with `403 — Cowork blocked this request: only git clone, git fetch and plain downloads from GitHub work here, not git push, other uploads or Git LFS.` (Last successful Claude push: f72ae89, 2026-11-11.) Clone/fetch still work, so use them for verification only. Publishing is now done by `scripts/auto_push.sh`, run daily at 8:15 AM by launchd (`scripts/com.tedmiller.studyguide-autopush.plist`, installed with `scripts/install_auto_push.sh`). It runs outside Cowork, pushes every repo-tracked file that differs from origin/main (never `.github/` — the local `static.yml` is stale — and never untracked/new files), sets the `index.html` date to today when needed, follows the read-only credential rule, and writes `scripts/last_push_status.json` + `scripts/auto_push.log`. Claude sessions: do NOT attempt `git push`; finish local edits and let the 8:15 job publish. Check `scripts/last_push_status.json` — if `result` is `failed`, surface it (digest email / notification). New files that need to be in the repo must be added once manually by Ted.

## Source of Truth
- Vehicle compartment inventories come from the Google Docs linked in `doc_timestamps.json`
- Shift rig check PDFs are generated by `build_rig_check_pdfs.py` and stored in the Shift Guides Drive folder
- Always pull live Google Doc content before updating the HTML or PDFs — never rely on cached versions
- `changes_today.json` is the intra-run handoff between the two phases of `morning-doc-sync`. Phase 1 resets it to `{}` as its first step, then records `{vehicle: {compartment: [added_item, ...]}}` for every vehicle with genuinely new items (via `sync_helper.reset_changes_today()` / `get_added_items()` / `record_change()`) before overwriting the snapshot baseline. Phase 2, at the end of that same run, reads it and drafts a single digest "New Item" alert email covering every affected vehicle that day — never one email per vehicle, to avoid flooding the chief's inbox. If that day's `index.html` change couldn't be published to GitHub (see point 4 of the GitHub Sync rule above), Phase 2's email must also carry the unresolved-publish warning — send the digest either way, but don't let a stuck push go unmentioned just because there happened to be no new equipment items to report that day. The standalone `vehicle-new-item-email-alert` scheduled task is disabled (superseded, not deleted) — it used to run ~55 minutes later as a separate task with its own baseline snapshot and its own git sync; merging it into `morning-doc-sync` as Phase 2 gave true completion-based sequencing (no fixed time gap to guess at) and means the email-drafting step no longer needs git or file-deletion permissions at all. Don't repurpose `changes_today.json` for anything else; it's a same-day, single-purpose handoff, fully overwritten every run.
- `sync_helper.py`'s `parse_html_section()` raises `SyncParseError` (added 2026-08-18) when a vehicle's section markup can't be parsed cleanly — a wrong `VEHICLE_SECTION_IDS` id, a renamed CSS class, or partially-dropped compartments all surface as a loud, specific error instead of a silently wrong diff. Don't catch `SyncParseError` and fall back to treating it as "0 compartments" — it means the parser or the markup needs fixing before that vehicle's diff can be trusted. See the exception's docstring and the HISTORY/WARNING note on `parse_html_section()` for the three real bugs (Engine 62, Brushtruck 62, Medic 62) this replaced a comment-only warning for.
