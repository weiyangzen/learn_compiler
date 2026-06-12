# Research: sources/distcc/bench/statistics.py

## Purpose
`statistics.py` provides minimal numeric helpers for the benchmark summary layer: mean, variance, and standard deviation.

## Important APIs/Data Structures
- `mean(m)` returns the arithmetic mean or `None` for an empty list.
- `var(m)` computes sample variance with denominator `n - 1`, returning `None` when fewer than two samples exist.
- `std(m)` returns `sqrt(var)` when variance is available.

## Control Flow
All functions are straight-line computations over the input sequence. `std` delegates to `var`, which delegates to `mean`.

## Dependencies
- Standard `math` only.

## Integration Points
- Imported by `Summary.py` to format benchmark result aggregates.

## Risks
- The module name collides with Python 3’s standard-library `statistics`, which can confuse imports in mixed environments.
- The implementation is intentionally tiny and lacks numeric robustness for very large or pathological datasets.

## Test/Build Signals
No tests are defined here. The practical signal is whether `Summary.print_table` can compute and print benchmark aggregates without exceptions.
