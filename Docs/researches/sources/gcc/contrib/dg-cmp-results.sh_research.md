# Research: sources/gcc/contrib/dg-cmp-results.sh

## Purpose
`dg-cmp-results.sh` compares one variant section from two DejaGNU log files and reports status transitions such as `PASS->FAIL`, `FAIL->PASS`, new tests, or disappeared tests. Verbosity levels control whether only degradations, then improvements, then absent tests, and finally unchanged tests are shown.

## Important APIs/Data Structures
The shell front-end extracts a single variant block from each file into sorted temporary files prefixed with `O:` and `N:`. The core comparison logic lives in an embedded AWK script that maintains a FIFO queue with `push`, `peek`, `drop`, and `compare` functions to align possibly repeated test names across old and new runs.

## Control Flow
The script parses repeated `-v` flags, validates the three required operands, and checks that the requested variant exists in both files. It prints the non-summary prologues from both logs, then uses `sed` and `sort` to isolate and normalize interesting result lines. A merged sort feeds the AWK comparator, which handles tests only in the new file, only in the old file, status changes, and unchanged statuses according to verbosity. Temporary files and the generated AWK program are deleted before exit.

## Dependencies
It relies on `bash`, `uname`, `grep`, `sed`, `sort`, `basename`, and `awk`. Platform-specific handling picks `sed -E` versus `sed -r` based on `uname -s`.

## Integration Points
The script fits into GCC/binutils/gdb DejaGNU workflows where a user wants to compare one `Running target ...` subsection between two log files without first combining or rewriting the whole logs. The empty-string variant convention supports selecting the first target block when no explicit variant name is present.

## Risks
Matching is sensitive to exact DejaGNU formatting and to the assumption that repeated tests appear in the same order across both files. The script creates temporary files with predictable names in `TMPDIR`, which is functional but not robust against hostile environments. Variant names containing regex metacharacters require caller-side escaping, as noted in usage.

## Test/Build Signals
There is no standalone test harness. Built-in signals include early variant existence checks, progressively richer verbosity modes for manual validation, and deterministic normalized output of transitions such as `NA->FAIL` or `PASS->XFAIL`.
