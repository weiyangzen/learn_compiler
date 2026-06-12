# Research: sources/coccinelle/tools/process_isoprofile.ml

## Purpose
Post-processes profiling logs produced by Coccinelle’s `-profile_iso` mode and compares ISO-enabled versus ISO-disabled runs.

## Important APIs/Data Structures
- `type more = MORE | NOMORE | INFO ... | CONT` models stream parsing state.
- `read_data_one` parses one profiled block.
- `read_data` aggregates per-run timing tables.
- `process_files iso_file noiso_file` computes min/max/average and overhead percentages.

## Control Flow
The program reads two filenames from `Sys.argv`, skips the first run, groups subsequent runs by separator lines, extracts timing fields, then prints summary statistics about total overhead, parsing overhead, and matching overhead.

## Dependencies
Uses OCaml stdlib I/O plus `Str` for splitting and pattern matching over profiling lines.

## Integration Points
This is a standalone analysis helper for developers evaluating ISO matching cost; it consumes profiler text output rather than project ASTs.

## Risks
Parsing is format-fragile: it assumes exact header counts, exact timing labels, and sentinel lines like `=` and `ls`. Small profiler output changes will break it.

## Test/Build Signals
No embedded tests. A successful run is indicated by printed aggregate metrics for both input files.
