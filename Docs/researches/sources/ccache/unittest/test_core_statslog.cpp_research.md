# Research: sources/ccache/unittest/test_core_statslog.cpp

## Purpose
This file checks text-log based statistics accumulation in `core::StatsLog`.

## Important APIs/data structures
- `core::StatsLog(path).read()`.
- `StatsLog::log_result(source, statistic_names)`.
- `StatisticsCounters` returned from `read()`.
- `core::Statistic` enum names such as `direct_cache_hit` and `cache_miss`.

## Control flow
The first test writes a small log containing a comment and one statistic name, then verifies that `read()` increments the right counter. The second test appends two logical results and checks that the on-disk log format is `# <source>` followed by one statistic name per line.

## Dependencies
The suite includes `ccache/core/statslog.hpp`, `ccache/util/file.hpp`, doctest, and `testutil.hpp`.

## Integration points
`StatsLog` bridges human-readable log files and structured counter aggregation. It complements binary or numeric stats-file handling by validating the append/read text path.

## Risks
The suite is format-sensitive and assumes exact newline layout and comment handling. It does not cover malformed statistic names, concurrent appends, or large logs.

## Test/build signals
The `core::StatsFile`-named suite is a small regression check that stats logs remain parseable and append in the expected text format.
