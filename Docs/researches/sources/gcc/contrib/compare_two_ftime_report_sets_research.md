# Research: sources/gcc/contrib/compare_two_ftime_report_sets

## Purpose
This Python script statistically compares two sets of GCC `-ftime-report` logs. Each globbed file set is treated as a sample of compilation-time observations, and the script reports whether one sample appears slower or faster with a configurable confidence threshold.

## Important APIs/Data Structures
Key utility functions include `match_files`, `lines_containing_pattern`, `split_time_report`, `extract_cpu_time`, and `sum_values` for log extraction. Statistical state is modeled by `Accumulator`, `Sample`, and `Comparison`, while Student's t-distribution support is implemented by the in-file `t_dist_table` plus lookup helpers like `find_t_dist_value`, `find_t_dist_alpha`, and `find_t_dist_degree`.

## Control Flow
`command_two_timevar_logs()` parses positional CLI arguments directly from `sys.argv`, defaulting to pattern `TOTAL` and confidence `95`. For each file set, `sample_from_timevar_logs()` expands the glob, extracts matching `-ftime-report` lines, converts them to summed CPU times, builds a `Sample`, and prints descriptive statistics. `compare_two_timevar_logs()` then computes a `Comparison` object and prints the inferred percentage delta and whether the requested confidence was achieved.

## Dependencies
The script uses only standard-library modules: `os`, `sys`, `fnmatch`, `glob`, `re`, and `math`. No external numerical package is required because all statistics and t-distribution lookup are implemented inline.

## Integration Points
Its inputs are compiler logs containing embedded `-ftime-report` output. It can compare whole-run totals or narrower regex-selected phases such as parsing, making it useful in compiler performance investigations or regression tracking scripts.

## Risks
The statistics are intentionally approximate: confidence values are snapped to table entries, trial-count estimation is described in-file as unreliable, and sample size below three aborts execution. Parsing is tightly coupled to the exact textual layout of `TOTAL` and timevar lines, so format drift in GCC logs would break extraction. File ordering from glob expansion is not stabilized, though the aggregate statistics are order-insensitive.

## Test/Build Signals
There is no formal unit test module. The main signals are the explicit sample-size guard (`Samples must contain three trials.`), verbose printed sample summaries, and the documented command-line usage paths in the module docstring.
