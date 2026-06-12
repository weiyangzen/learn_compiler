# Research: sources/ccache/unittest/test_storage_local_statsfile.cpp

## Purpose
This file specifies numeric stats-file handling for local storage, covering reads of missing, malformed, current, and forward-compatible files plus atomic updates.

## Important APIs/data structures
- `storage::local::StatsFile(path).read()`.
- `StatsFile::update(callback)`.
- `StatisticsCounters` and `core::Statistic` enum slots.

## Control flow
The suite first verifies that missing or malformed files fall back to zeroed counters sized to `Statistic::END`. It then reads a valid numeric fixture, checks support for files containing future counters beyond the current enum range, and finally uses `update()` to mutate persisted counters through a callback and read the results back.

## Dependencies
It includes `ccache/storage/local/statsfile.hpp`, `ccache/core/statistic.hpp`, `ccache/util/file.hpp`, `ccache/util/format.hpp`, doctest, and `testutil.hpp`.

## Integration points
This module is the numeric counterpart to `core::StatsLog`. Forward-counter support shows that on-disk stats are designed to survive enum growth across versions.

## Risks
The suite assumes permissive behavior for malformed files by returning zeroed counters instead of failing hard. Any file-format change or stricter parser policy would require test updates.

## Test/build signals
The `storage::local::StatsFile` suite signals compatibility of local on-disk stats persistence and update logic.
