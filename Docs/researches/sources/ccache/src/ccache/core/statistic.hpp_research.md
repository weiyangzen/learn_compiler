# Research: sources/ccache/src/ccache/core/statistic.hpp
## Purpose
Declares the canonical statistics counter IDs and the output-format enum used across cache accounting, reporting, and stats-log replay.

## Important APIs/Data Structures
- `enum class Statistic` defines storage-order indices for all counters, including hit/miss classes, uncacheable reasons, remote/local storage metrics, and subdirectory size/file counters.
- `enum class StatisticsFormat { Tab, Json };`

## Control Flow
- No logic here; the numeric ordering is the key behavior because other code indexes vectors and serialized stats using these enum values.

## Dependencies
- Self-contained apart from the enclosing `core` namespace.

## Integration Points
- `StatisticsCounters` stores values indexed by `Statistic`.
- `Statistics` maps these IDs to printable names and formats.
- Local storage and stats log code rely on stable ordering for persistence and aggregation.

## Risks
- The comment explicitly says statistics are in storage order, so inserting or renumbering entries affects compatibility and any code assuming fixed offsets.
- Offset-based families (`subdir_files_base`, `subdir_size_kibibyte_base`) require callers to handle ranges carefully.

## Test/Build Signals
- Presence of obsolete fields shows backward-compatibility pressure; tests likely need to preserve older counter layouts and machine-readable output expectations.
