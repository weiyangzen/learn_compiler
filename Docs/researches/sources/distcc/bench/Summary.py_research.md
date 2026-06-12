# Research: sources/distcc/bench/Summary.py

## Purpose
`Summary.py` stores benchmark outcomes and renders a human-readable timing table summarizing different project/compiler runs.

## Important APIs/Data Structures
- `Summary._table` is an ordered list of `(project_name, compiler_name, result)` tuples.
- `store` appends either a failure string or a list of `Build.TimeInfo` records.
- `print_mean_and_sd` computes and prints mean and standard deviation using the local `statistics.py` helper module.
- `print_table` emits environment metadata and one row per benchmark result.

## Control Flow
Benchmark execution accumulates rows through `store`. Later `print_table` prints a banner, date, `DISTCC_HOSTS`, host count, local CPU count, and `uname -a`, then formats either failure markers or aggregate timing metrics for each row. CPU time, CPU utilization, and include-server timing are derived from the stored `TimeInfo` values.

## Dependencies
- Local modules `buildutil` and `statistics`.
- Standard `os`, `time`, and `sys`.
- External `uname -a` through `os.system`.

## Integration Points
- Consumed by `benchmark.py` as the central results sink.
- Depends on `Build.py` to provide `TimeInfo` lists with optional `include_server` timing.

## Risks
- The file uses Python 2 print syntax and an imported module named `statistics`, which shadows the modern stdlib name under Python 3.
- `print_mean_and_sd` references `sd_space`, which is not defined in this file, so the `mean is None` branch is unsafe.
- Output formatting is side-effect oriented and hard to reuse programmatically.

## Test/Build Signals
The build signal is a coherent benchmark summary table. Failures show up as malformed output, exceptions during aggregation, or missing timing fields while running `benchmark.py`.
