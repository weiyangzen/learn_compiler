# Research: sources/ccache/unittest/test_core_statisticscounters.cpp

## Purpose
This file verifies the low-level mutation semantics of `core::StatisticsCounters`, including raw-index access, future counter support, and saturating decrement behavior.

## Important APIs/data structures
- `StatisticsCounters::size`, `get`, `set`, `get_raw`, `set_raw`.
- `StatisticsCounters::increment(Statistic, delta)` and `increment(updates)`.
- `core::Statistic` enum and its `END` sentinel.

## Control flow
The single test case branches into subcases that cover typed access, raw index access, insertion of counters beyond the current enum range, single-counter increments with negative deltas, and bulk counter updates. The negative update case confirms counters do not wrap below zero.

## Dependencies
It uses `ccache/core/statistic.hpp`, `ccache/core/statisticscounters.hpp`, doctest, and `testutil.hpp`.

## Integration points
These counters back stats files, stats logs, and stats aggregation. Future-counter support is important for forward compatibility with newer on-disk formats.

## Risks
The suite focuses on arithmetic behavior, not serialization or concurrent access. Changes to saturation semantics or storage layout will surface here quickly.

## Test/build signals
Passing `core::StatisticsCounters` indicates that the basic counter container still honors non-wrapping arithmetic and raw-index compatibility.
