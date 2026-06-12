# Research: sources/gcc/contrib/gcc-changelog/git_email.py

## Purpose
`git_email.py` adapts `git format-patch` emails into the `GitCommit` validation pipeline. It parses email headers, subject/body text, and unified diffs, then validates the patch's ChangeLog content as if it were a commit.

## Important APIs/Data Structures
`GitEmail` subclasses `GitCommit`. It uses constants for `Date:`, `From:`, and `Subject:` prefixes, `subject_patch_regex` to strip `[PATCH ...]`, and `PatchSet`/`PatchedFile` from `unidiff` to enumerate modified files. Parsed patch metadata is converted into a `GitInfo` instance before calling the `GitCommit` initializer.

## Control Flow
`GitEmail.__init__` reads the entire patch file, parses the diff with `PatchSet`, scans the header up to the `---` separator to extract date, author, and folded subject, strips patch prefixes from the subject, builds the commit message as `[subject] + body`, and translates each diff file into `A`/`D`/`M` operations, expanding renames into delete-plus-add pairs. The CLI then either scans every file under `patches/` or validates a named patch and prints errors, warnings, or synthesized ChangeLog output.

## Dependencies
It depends on `os`, `re`, `sys`, `itertools.takewhile`, `dateutil.parser.parse`, local classes from `git_commit`, and the external `unidiff` package. Rename handling is conditional on `unidiff` feature support.

## Integration Points
This tool is the patch-email frontend for the `gcc-changelog` stack, useful for validating mailed patches before commit. The shared `GitCommit` base ensures email validation and repository-commit validation follow the same policy.

## Risks
Correct behavior depends on `git format-patch` structure, especially the `---` separator and `a/`/`b/` prefixes. Missing or incompatible `unidiff`/`dateutil` installations break execution. Header parsing is intentionally simple and could mis-handle unusual email constructs outside GCC's normal patch style.

## Test/Build Signals
The adjacent `test_email.py` file provides extensive behavioral coverage. At runtime, the script prints `OK` plus rendered ChangeLog output for valid patches, or detailed error output and nonzero exit status for invalid ones.
