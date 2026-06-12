# Research: sources/coccinelle/ocaml/externalanalysis.ml

## Purpose
This module loads results produced by external analysis tools and makes them queryable by source location. It currently specializes in integer-set and integer-range style results while preserving unknown payloads as raw strings.

## Important APIs/data structures
The main structures are `PoslMap`, `StringMap`, `Int64Set`, `type bound = int64 option`, and `type result = IntSet | IntBounds | Other`. `current_map` is a singleton mutable store keyed as `filename -> begin_pos -> end_pos -> result list`. Key functions are `load_external_results`, `find_results`, `intersect_results`, `satisfy`, `satisfy1`, `for_all`, `exists`, `single_int`, `contains_int`, `has_only_nul`, `has_also_nul`, and `has_also_int`.

## Control flow
`load_external_results` reads a CSV-like file line by line, parses location and payload fields with `Str` regexes, converts payloads into `result`, and incrementally inserts them into nested maps. Queries call `find_results`, which locates the nearest enclosing begin and end positions using `PoslMap.find_nearest`. Predicate helpers then either test the full result list or reduce it through `intersect_results` before testing.

## Dependencies
The module depends on `Ast_c.posl` and `Ast_c.compare_posl` for location ordering, `Common.filename` for file keys, and `Str` for all parsing. It also relies on OCaml `Map`, `Set`, `Buffer`, and `Int64`.

## Integration points
`coccilib.mli` wraps this functionality in `Coccilib.Ana`, converting from script-level `pos` records to filename and coordinate queries. That makes external analyzer output available inside OCaml semantic-patch scripts.

## Risks
Input parsing is intentionally forgiving: malformed lines are skipped silently, which can hide data-quality problems. The global mutable `current_map` makes state process-wide and cumulative. The nearest-position lookup is a compatibility hack rather than a precise interval index, so ambiguous or overlapping ranges may resolve in surprising ways.

## Test/build signals
There are no direct tests in the file. The strongest build signals are the exported helper set in `externalanalysis.mli` and the fact that `coccilib` exposes wrappers for these predicates, which would break if the API drifted.
