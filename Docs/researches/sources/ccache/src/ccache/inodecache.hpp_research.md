# Research: sources/ccache/src/ccache/inodecache.hpp
## Purpose
Declares the shared inode-cache abstraction used to memoize file hashes based on stat identity.

## Important APIs/Data Structures
- `enum class ContentType { raw, checked_for_temporal_macros }` distinguishes hashing modes because the cached return value depends on whether source scanning occurred.
- Public API: constructor/destructor, `available`, `get`, `put`, `drop`, `get_path`, and debug counters.
- Internal forward declarations for `Bucket`, `Entry`, `Key`, and `SharedRegion`.

## Control Flow
- The constructor accepts a `min_age` override and documents the timestamp-race problem the cache is designed around.

## Dependencies
- Depends on `Hash`, `HashSourceCodeResult`, `util::Fd`, `util::MemoryMap`, filesystem paths, chrono, functionals, and a forward-declared `Config`.

## Integration Points
- Called by higher-level hashing utilities rather than directly by most compile logic.

## Risks
- The comments make clear that content type is part of the cache key; callers must choose the right mode or they can reuse an invalid result.

## Test/Build Signals
- Detailed race-condition documentation suggests behavior around fresh files and disabled min-age is intentionally testable.
