# Research: sources/cmake/Source/cmFileTimeCache.cxx

## Purpose
This file implements a simple in-memory cache for `cmFileTime` lookups so repeated timestamp comparisons do not hit the filesystem every time.

## Important APIs/Data Structures
- `Load` checks the unordered-map cache first, then calls `cmFileTime::Load` on misses and stores the result.
- `Remove` deletes one cached entry by filename.
- `Compare` loads two timestamps and returns `-1/0/+1` through an output parameter.
- `DifferS` loads two timestamps and returns whether they differ by at least one second.

## Control Flow
The cache is optimistic and sticky: once a file time is read successfully, later `Load` calls reuse it until an explicit `Remove`. `Compare` and `DifferS` both short-circuit to fallback answers on load failure instead of surfacing richer error detail.

## Dependencies
The implementation depends on `cmFileTime`, `std::unordered_map`, and standard move/value semantics.

## Integration Points
`cmFileCopier` owns a `cmFileTimeCache`, so this cache directly supports change-detection behavior in file copying and installation workflows.

## Risks
The cache can become stale if callers compare a file after it changed but before removing or reconstructing the cache. Error fallback is intentionally biased: `Compare` reports failure and a neutral result, while `DifferS` reports `true` when data cannot be loaded, favoring rebuild/copy decisions over false negatives.

## Test/Build Signals
Tests should cover cache hits, explicit eviction, stale-cache behavior expectations, comparison output values, and the asymmetric fallback policy on load failure. Build sensitivity is low.
