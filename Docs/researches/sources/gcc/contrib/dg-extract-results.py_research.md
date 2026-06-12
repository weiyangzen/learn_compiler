# Research: sources/gcc/contrib/dg-extract-results.py

## Purpose
`dg-extract-results.py` merges multiple DejaGNU `.sum` or `.log` files into unified output for selected tools and target variations. It is the richer Python implementation that the shell wrapper prefers because it is faster and produces more stable merged results.

## Important APIs/Data Structures
The object model is `ToolRun -> VariationRun -> HarnessRun -> Segment`. `VariationRun` stores headers, per-variation summary counts, and harnesses; `HarnessRun` stores keyed text segments, empty segments, and sorted results; `Prog` owns regexes, global prologue/epilogue state, known summary line prefixes in `count_names`, and all parsed tool runs. `safe_open()` and a `surrogateescape` stdout wrapper preserve non-UTF-8 log bytes.

## Control Flow
`Prog.parse_cmdline()` reads `-l`, `-t`, and `-L`, then `parse_file()` walks each input file line by line. It recognizes variation lists, tool banners, `Running target` blocks, ACATS special cases, summary counts, and completion lines, delegating detailed run parsing to `parse_run()` and `parse_acats_run()`. After parsing, the program emits merged headers, per-tool and per-variation runs, synthesized summaries from accumulated counts, and trailing version output while preserving ordering using result keys and harness names.

## Dependencies
The script uses standard-library modules `sys`, `getopt`, `re`, `io`, `datetime`, and `operator`. It does not require external Python packages, but it is designed as a drop-in replacement for the shell script `dg-extract-results.sh`.

## Integration Points
It consumes raw DejaGNU output from parallel test shards and produces merged `.sum` or `.log` streams that downstream scripts such as result comparators can process as if the test run were single-threaded. The wrapper script probes for a compatible Python and `exec`s into this file when available.

## Risks
The parser is intentionally strict about recognizable structure and will abort on unknown summary lines or malformed sequencing. Ordering of merged log segments depends on detected harness/test keys; if result lines are missing or unusual, segment placement can degrade. Global `strict` and `sort_logs` module switches are fixed in-file rather than exposed as options.

## Test/Build Signals
There is no adjacent unit test file, but the module contains many internal validity checks via `fatal()`. Successful merges preserve summary counts, earliest `Test Run By` lines, latest completion lines, and ACATS-specific failure lists, all of which provide strong runtime signals when comparing merged output to original shards.
