# Research: sources/gcc/contrib/gcc-changelog/git_repository.py

## Purpose
`git_repository.py` bridges a live git repository to the `GitCommit` validator by converting git revisions into `GitInfo` objects with author, date, commit message, and modified-file metadata.

## Important APIs/Data Structures
Its primary API is `parse_git_revisions(repo_path, revisions, ref_name=None)`. Inside, `commit_to_info()` uses GitPython to load a commit, diff it against `commit~`, derive `A`/`D`/`M` statuses with rename expansion, and build a `GitInfo`; each result is then wrapped as a `GitCommit` with the same hook for cherry-pick/revert lookups.

## Control Flow
The function opens a `Repo`, defines the conversion closure, resolves either a single commit or a revision range, constructs `GitCommit` objects for each selected commit, closes the repository, and returns the parsed list. If a commit lookup fails, `commit_to_info()` returns `None`.

## Dependencies
It depends on `datetime.datetime`, GitPython's `Repo`, and local imports from `git_commit`. If GitPython is unavailable, the module prints installation guidance and exits immediately at import time.

## Integration Points
This module is the live-repository backend for `git_check_commit.py` and `git_update_version.py`. The `commit_to_info_hook` it passes into `GitCommit` is also what enables revert/cherry-pick validation against other commits.

## Risks
Diffing each commit against `commit~` assumes accessible parent history and normal commit topology; root commits or unusual history can degrade behavior. Import-time `exit(1)` on missing GitPython is convenient for CLI tools but awkward for library reuse and automated embedding.

## Test/Build Signals
There is no direct test file here, but correct operation is indirectly exercised by tools that consume parsed commits. Successful output is a list of `GitCommit` objects ready for validation; failures surface early as import or commit-resolution errors.
