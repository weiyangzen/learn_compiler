# Research: sources/gcc/contrib/gcc-changelog/git_check_commit.py

## Purpose
`git_check_commit.py` is a CLI validator for GCC ChangeLog formatting in one commit or a revision range. It reports whether each parsed commit passes the `GitCommit` checks and can optionally print synthesized ChangeLog entries and warnings.

## Important APIs/Data Structures
The script's main helper is `nonzero_uint()` for validating `--num-commits`. Parsed arguments feed directly into `parse_git_revisions()`, which yields `GitCommit` objects exposing `success`, `warnings`, `errors`, `original_info.hexsha`, and `print_output()`.

## Control Flow
Argument parsing supports revision selection, repository path, verbose mode, ChangeLog printing, and a shorthand commit-count range. If `--num-commits` is used with a revision range, the script aborts early. It then iterates parsed commits, prints `Checking <sha>: OK|FAILED`, optionally prints changelog output and warnings, prints errors for failures, and exits nonzero if any commit failed.

## Dependencies
It depends on `argparse` and on the local `git_repository.parse_git_revisions`, which in turn requires GitPython and `git_commit.py`. The script itself has no external network dependency.

## Integration Points
This is the end-user validation frontend for the `gcc-changelog` toolset. It can be used in local commit hooks, CI checks, or maintainer review workflows to enforce GCC commit-message/ChangeLog conventions.

## Risks
Behavior is almost entirely delegated to `GitCommit`, so any bugs there propagate here. The script prints and exits directly at module import time, making it unsuitable for reuse as a library without refactoring.

## Test/Build Signals
Successful checks print `OK`; failures print `FAILED` plus detailed `ERR:` lines and optional verbose context. Exit status `1` signals that at least one commit violated the ChangeLog rules.
