# Research: sources/gcc/contrib/git-fix-changelog.py

## Purpose
This script repairs the current commit message when GCC ChangeLog entries mention stale filenames, especially `.c` versus `.cc` mismatches reported by the changelog verifier.

## Important APIs/data structures
The main helper is `replace_file_in_changelog(lines, filename, fixed)`, which progressively strips leading path components so partially qualified filenames can still be matched and replaced. The script relies on `verify_script = contrib/gcc-changelog/git_check_commit.py` and on verifier output lines containing `unchanged file mentioned ... did you mean`.

## Control flow
The script runs the verifier on `HEAD`. If verification succeeds, it does nothing. If verification fails, it reads the current commit message, scans verifier stdout for filename-suggestion diagnostics, extracts the stale and suggested filenames, and applies replacements only when both paths have the same slash depth. If at least one replacement occurred, it writes a temporary amended message file and runs `git commit --amend -F`.

## Dependencies
Depends on `git`, the `gcc-changelog` verifier script, Python 3 stdlib, and commit-message conventions that preserve quoted filenames in verifier output.

## Integration points
Used directly and also chained by `git-backport.py`. It sits between commit generation and final validation.

## Risks
The parser is tightly coupled to the verifier’s diagnostic wording. It only handles one class of mismatch and rewrites the most recent commit in place. Failures in amend flow can leave temp files behind until cleanup runs.

## Test/build signals
Success emits either `Commit message updated: N file(s) renamed.` or `Commit message has not been updated.` The upstream verifier’s return code is the trigger signal.
