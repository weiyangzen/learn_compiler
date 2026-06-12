# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/stringMap.ml

## Purpose
This module specializes `Map.Make(String)` with a few convenience operations used throughout Menhir's grammar and analysis code.

## Important APIs/Data Structures
- It includes the full `Map.Make(String)` implementation.
- Added helpers are `cardinal`, `filter`, `restrict`, `domain`, and `multiple_add`.
- `multiple_add` targets maps whose values are lists and prepends a new payload onto the existing bucket.

## Control Flow
- All helpers are simple folds over the underlying map.
- `filter` rebuilds a new map by retaining entries that satisfy `pred key value`.
- `restrict` delegates to `filter` with `StringSet.mem`.
- `domain` accumulates keys into a `StringSet`.
- `multiple_add` performs a `find`, defaults to `[]` on `Not_found`, then re-adds the extended list.

## Dependencies
- Depends on standard `Map.Make(String)` and on sibling module `StringSet`.
- Uses exceptions from the standard map API for the `multiple_add` fallback path.

## Integration Points
- Grammar-shaped structures such as rules, token tables, and type environments often use string-keyed maps, so these helpers reduce boilerplate around reachability and symbol filtering.
- `reachability.ml` directly uses `restrict` to trim grammar components.

## Risks
- `cardinal` recomputes the count with a fold instead of relying on hidden tree metadata, so it is linear-time.
- `multiple_add` prepends rather than appends, which can reverse insertion order if callers assume stable ordering.

## Test/Build Signals
- The helpers are thin wrappers, so their main contract is semantic clarity rather than algorithmic novelty.
- The use of `StringSet` and `StringMap` together is a recurring pattern in grammar analyses, making these utilities foundational.
