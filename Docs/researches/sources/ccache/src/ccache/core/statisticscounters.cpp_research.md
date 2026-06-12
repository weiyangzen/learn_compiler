# Research: sources/ccache/src/ccache/core/statisticscounters.cpp
## Purpose
Implements the mutable container that stores all statistic counter values and supports offset-based families and saturating decrements.

## Important APIs/Data Structures
- Constructors allocate storage sized to `Statistic::END` and optionally pre-increment specified counters.
- Accessors/mutators: `get`, `get_offsetted`, `get_raw`, `set`, `set_offsetted`, `set_raw`, `increment`, `increment(const StatisticsCounters&)`, `increment_offsetted`, `size`, and `all_zero`.
- Backing store is `std::vector<uint64_t> m_counters`.

## Control Flow
- Most operations translate `Statistic` to an index and either assert bounds or resize on demand.
- Increment paths clamp negative results at zero instead of underflowing unsigned counters.
- Merging another `StatisticsCounters` resizes to the larger vector and combines values index-by-index.

## Dependencies
- Depends on `Statistic` ordering and `util::assertions`.

## Integration Points
- Local storage, stats log replay, and statistics formatting all use this container as the canonical counter representation.

## Risks
- `increment` and merge paths cast through `int64_t`; extremely large counter values could overflow that intermediate representation if ever pushed far beyond expected operational ranges.
- `get_raw` asserts index validity rather than returning a safe default, so callers using raw indexes must already know the layout.

## Test/Build Signals
- Resize-on-write behavior and zero clamping are core semantics worth direct tests, especially for offsetted counter families and decrements.
