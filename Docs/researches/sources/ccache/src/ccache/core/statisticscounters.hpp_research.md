# Research: sources/ccache/src/ccache/core/statisticscounters.hpp
## Purpose
Declares the statistics counter container that wraps a vector of 64-bit counters keyed by `Statistic`.

## Important APIs/Data Structures
- Constructors for empty, single-statistic, and initializer-list setup.
- Full counter API for get/set/increment operations, raw indexing, offsetted access, equality, and zero checks.

## Control Flow
- No nontrivial inline behavior besides equality operators; callers use this as a mutable value object.

## Dependencies
- Depends on `Statistic`, vector storage, and standard integer/container headers.

## Integration Points
- Shared by statistics formatting, stats-log replay, and storage-maintained stats files.

## Risks
- Raw and offsetted APIs expose the storage layout directly, which is convenient but tightly couples callers to enum ordering.

## Test/Build Signals
- Equality operators support snapshot-style assertions in tests and make the type easy to compare in storage/reporting checks.
