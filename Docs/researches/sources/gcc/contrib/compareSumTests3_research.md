# Research: sources/gcc/contrib/compareSumTests3

## Purpose
`compareSumTests3` is a Perl CLI for two-way or three-way comparison of DejaGNU `.sum` files. It classifies differences as improvements, regressions, or miscellaneous changes and can narrow output to selected run-pair deltas with `-i`/`-x` filters.

## Important APIs/Data Structures
It uses `Getopt::Long` to parse `-p`, `-i X:Y`, and `-x X:Y`. Inputs are stored in `@sumfiles`; pair filters are normalized into zero-based `@inc_changes` and `@exc_changes`. The main result structure is `%analyzed_results`, expected to contain categories keyed by `improvements`, `regressions`, and `miscellaneous`, each holding test objects with `name` and `data` arrays.

## Control Flow
The script validates option combinations, requires either two or three positional files, then verifies each path is a regular file. It converts `-i`/`-x` operands from human run numbers to array indices, calls `compareSumFiles(\@sumfiles)`, and prints category summaries. In three-way mode it emits per-run subgroup counts and labels the odd run out; in two-way mode it prints flatter summaries. Plain mode changes output prefixes to machine-friendly `I`/`R` markers.

## Dependencies
Direct dependencies are core Perl modules `Getopt::Long` and `FindBin`, plus a local `dglib` loaded from the script directory. The script expects a `compareSumFiles` symbol to be available at runtime, but that symbol is not defined in this file and is not exported by the listed `sources/gcc/contrib/dglib.pm`, making it an external or incomplete dependency within the allowed subset.

## Integration Points
This tool is meant to sit in the DejaGNU result-analysis workflow, consuming `.sum` outputs and producing human-readable or pipe-friendly deltas. The POD usage examples show it as a terminal utility for comparing old versus new compiler runs and for suppressing repeated historical differences.

## Risks
The unresolved `compareSumFiles` dependency is the largest file-scoped risk: in the listed subset, the script is not independently runnable. Output formatting also assumes every result object has a three-element `data` array even in two-way mode, which is a potential formatting mismatch if the producer returns only two entries. Option validation is strict but error messages are intentionally minimal.

## Test/Build Signals
There is no self-test harness in the file. Operational signals are the usage text, POD documentation, regular-file checks for all inputs, and exit status `1` on invalid invocation. Runtime success depends on the missing comparison implementation being resolvable from the surrounding toolchain.
