# Research: sources/cargo/src/cargo/util/counter.rs

## Purpose
This file implements a tiny fixed-size rolling metrics counter for rate calculations, intended to report recent per-second progress from the last `N` samples only.

## Important APIs/data structures
- `MetricsCounter<const N: usize>`: stores a circular buffer of `(usize, Instant)` samples and the write index.
- Methods:
  - `new`
  - `add`
  - `rate`.

## Control flow
Initialization fills all slots with the same starting sample and asserts `N > 0`. Each `add` overwrites the current oldest slot and advances the ring index. `rate` compares the newest sample against the oldest retained sample, divides count delta by elapsed seconds, and returns `0.0` instead of `NaN` when timestamps collapse.

## Dependencies
Only `std::time::Instant` is used.

## Integration points
This is a general utility and appears designed for progress/throughput reporting elsewhere in Cargo without heap allocation or unbounded history.

## Risks
- It assumes monotonically increasing counters; decreasing `usize` values would underflow the subtraction.
- Very short or identical timestamps produce `NaN`, which is masked to `0.0`; that is safe but may hide sampling issues.

## Test/build signals
The file includes unit tests covering rolling-rate behavior and the zero-slot panic case, which gives good confidence in the ring-buffer math.
