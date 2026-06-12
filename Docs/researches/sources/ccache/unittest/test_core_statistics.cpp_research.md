# Research: sources/ccache/unittest/test_core_statistics.cpp

## Purpose
This file checks that `core::Statistics` reports the correct logical statistic IDs from populated counters.

## Important APIs/data structures
- `core::StatisticsCounters` for storing raw counter values.
- `StatisticsCounters::increment`.
- `core::Statistics(counters).get_statistics_ids()`.
- `core::Statistic` enum identifiers.

## Control flow
A single test populates several counters, including one storage metric (`cache_size_kibibyte`) that should not appear in the returned ID list. It then verifies that `get_statistics_ids()` emits only the expected named logical statistics in sorted order.

## Dependencies
The suite depends on `ccache/core/statistic.hpp`, `ccache/core/statistics.hpp`, doctest, and `testutil.hpp`.

## Integration points
This logic affects stats reporting and any interface that enumerates visible statistics rather than raw counter slots.

## Risks
Coverage is narrow and assumes current inclusion/exclusion policy for visible statistic IDs. If new counters are added or reporting policy changes, the expected list will need maintenance.

## Test/build signals
The `core::Statistics` suite is a light regression signal for user-visible stats enumeration behavior.
