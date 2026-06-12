# Research: sources/gcc/contrib/prepare-commit-msg

## Purpose
Implements a Git `prepare-commit-msg` hook that auto-inserts GCC ChangeLog text into commit messages by diffing staged changes and piping the patch through `git gcc-mklog`.

## Important APIs/Data Structures
The script interprets Git hook arguments `COMMIT_MSG_FILE`, `COMMIT_SOURCE`, and `SHA1`, chooses an appropriate `git diff` command, and honors GCC-specific configs such as `gcc-config.mklog-hook-type` and `gcc-config.diff-file`. The `smart-amend` path uses `contrib/gcc-changelog/git_email.py` to decide whether an amended commit message already matches staged changes.

## Control Flow
It exits early unless `contrib/mklog.py` exists, the commit message file exists, and `GCC_FORCE_MKLOG` is set. It then determines whether the operation is a new commit, amend, reuse-message, or copy-message case, optionally saves the diff, adds `--default-prefix` when supported, and streams the diff into `git gcc-mklog -c <commit-msg-file>`.

## Dependencies
Requires Git, the GCC `git gcc-mklog` integration, and optionally `contrib/gcc-changelog/git_email.py`. It also uses `mktemp`, `tee`, and standard shell utilities.

## Integration Points
This hook is the bridge between staged source changes and the Python ChangeLog generator. It is meant to live inside GCC contributor Git workflows and respects repository-local Git configuration.

## Risks
The hook is intentionally opt-in via `GCC_FORCE_MKLOG`, so misconfiguration silently disables it. Amend detection is heuristic, and behavior varies with Git version support for `--default-prefix` and repository-specific helper commands.

## Test/Build Signals
No dedicated test file is listed for the hook itself. Its functional confidence comes from delegating generation to `mklog.py`, which has its own Python test suite.
