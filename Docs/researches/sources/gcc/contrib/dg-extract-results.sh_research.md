# Research: sources/gcc/contrib/dg-extract-results.sh

## Purpose
`dg-extract-results.sh` merges DejaGNU `.sum` or `.log` files for one tool and optionally selected target variants into a synthesized combined result stream. It is the older shell implementation, retained both as a fallback when Python is unavailable and as executable documentation of the merge algorithm.

## Important APIs/Data Structures
The script tracks `VARIANTS`, `TOOL`, and `MODE` (`sum` or `log`) from CLI flags. It builds a secure temporary directory, then generates AWK programs on the fly: `acats.awk` for ACATS format handling, `variants.awk` to collect target names, `guts.awk` to reorder and merge per-harness result bodies, `sums.awk` to aggregate per-variation summary counts, and `total.awk` for tool-wide totals.

## Control Flow
Startup first attempts to `exec` the Python implementation if a suitable interpreter and sibling `.py` file are available. If not, it parses options, verifies input files, normalizes binary-safe `grep` behavior, infers or filters the tool, handles the ACATS special path, determines active variants, prints a synthetic header, and loops over each variant. For every variant it merges harness bodies in experiment-file order, emits per-variant summaries when needed, then appends an overall summary and any compiler version trailer from the first input.

## Dependencies
It depends on POSIX shell plus `mktemp`, `awk` (`gawk`, `nawk`, or `awk`), `grep`, `sed`, `sort`, `head`, `tail`, `mv`, `cat`, and `expr`. The Python fast path also checks for modules `sys`, `getopt`, `re`, `io`, `datetime`, and `operator`.

## Integration Points
This script sits in front of parallel DejaGNU runs, producing merged outputs for downstream comparison scripts and test-result inspection. The sibling Python implementation is its primary optimization path, while the shell logic preserves portability to older systems.

## Risks
The shell version mutates input files if `grep --text` is unavailable, renaming them to `.orig` and rewriting printable projections, which is operationally risky. Large sections are implemented as generated AWK text, making maintenance harder and error surfaces broader. Behavior is tightly coupled to DejaGNU text layout and to ad hoc gfortran timeout/order hacks.

## Test/Build Signals
There is no separate test suite, but the wrapper’s interpreter probe, file-existence checks, variant-count checks, and synthesized summaries provide runtime validation. The existence of the Python delegation path is itself a build signal that the preferred implementation should normally be used.
