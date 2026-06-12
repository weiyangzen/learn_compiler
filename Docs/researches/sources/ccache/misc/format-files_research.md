# Research: sources/ccache/misc/format-files

## Purpose
This script batch-formats source files with the repository’s pinned `clang-format` wrapper or checks that formatting is already correct.

## Important APIs/Data Structures
- Flags: `--all`, `--check`.
- Temporary scratch file from `mktemp`.
- External helpers: `git ls-files`, `cmp`, `git diff`, and `misc/clang-format`.

## Control Flow
It parses optional mode flags, expands `--all` into tracked C/C++ source/header files excluding `src/third_party`, discovers the formatter wrapper, optionally prints its version in verbose mode, then for each file compares formatted output against the current file. In check mode it prints a normalized diff and exits nonzero on mismatches; otherwise it overwrites the file with the formatted content.

## Dependencies
It depends on the pinned `clang-format` wrapper, Git for `--all`, and standard shell utilities.

## Integration Points
- Supports local developer formatting and CI enforcement.
- Uses `misc/clang-format` to avoid relying on an arbitrary system formatter version.

## Risks
The recursive `exec sh "$0" ... $(git ls-files ...)` expansion can be sensitive to filenames with whitespace or shell metacharacters. For the repository’s typical source names this is likely acceptable but not fully robust.

## Test/Build Signals
In check mode the exit status is the signal. In rewrite mode, the script prints `Reformatted <file>` for changed files.
