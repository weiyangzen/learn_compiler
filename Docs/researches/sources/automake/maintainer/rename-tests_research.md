# Research: sources/automake/maintainer/rename-tests

## Purpose
- Maintainer helper that batch-renames Automake tests, prepares a commit message template, and updates `t/list-of-tests.mk` to keep the suite inventory aligned.

## Important APIs/Data Structures
- `fatal()` centralizes error reporting and immediate exit.
- Input is normalized through awk into `old new` path pairs rooted under `t/`.
- The script produces a sidecar commit-message template file named after the executable plus `.git-msg`.

## Control Flow
- Parses either stdin or a single mapping file, rejects malformed rows, then confirms it is being run from the Automake source-tree root.
- Builds a prepared commit message, performs `git mv` for every rename, conditionally rewrites `t/list-of-tests.mk`, and finishes with `git status` plus a notice.
- Uses `set -e -u`, so any failed rename, sed rewrite, or repository check aborts the run.

## Dependencies
- GNU sed, awk, git, and the presence of `bin/automake.in` plus `lib/Automake` as top-level source-tree markers.

## Integration Points
- Designed for maintainers managing the Automake testsuite inventory rather than for end-user builds.
- Keeps file renames and `t/list-of-tests.mk` synchronized so later maintainer checks see the renamed test set consistently.

## Risks
- The rename step is executed through shell-evaluated awk output, so malformed input would be dangerous if validation were weakened.
- Only GNU sed is accepted, and the script assumes git-managed paths and Automake-specific repository layout.

## Test/Build Signals
- Reports malformed mappings early, prints `git status` at the end, and leaves a generated commit-message template as a maintainer breadcrumb.
