# Research: sources/coccinelle/ocaml/externalanalysis.mli

## Purpose
This interface defines the public contract for consuming external-analysis results by source span and for testing common integer-related predicates over those results.

## Important APIs/data structures
It exposes `Int64Set`, `bound`, and `result`, plus formatting helpers `show_bound` and `show_result`. The query surface includes `load_external_results`, `find_results`, `intersect_results`, higher-order predicates `satisfy`, `satisfy1`, `for_all`, `for_all1`, `exists`, and convenience predicates such as `single_int`, `contains_int`, `has_only_nul`, `has_also_nul`, and `has_also_int`.

## Control flow
The file is declarative. The intended flow is: load an analysis file once, query by `(filename, begin_pos, end_pos)`, and then evaluate raw or reduced predicates over the resulting `result` values.

## Dependencies
The interface depends on `Common.filename` and `Ast_c.posl` for location-based queries. Its type-level coupling to `int64` and `Int64Set` reflects the current integer-focused analysis model.

## Integration points
This API is consumed by the `Coccilib.Ana` wrapper in `coccilib.mli`, which adapts it for script-level positions. It also provides a clean boundary between external result parsing and higher-level scripting features.

## Risks
The interface encodes a narrow result model centered on integers, so adding richer external-analysis payloads would likely require signature changes or more `Other string` handling. Because it is used through wrappers, accidental renames or predicate semantic changes can ripple into script behavior.

## Test/build signals
The `.mli` gives a stable compilation target for callers. The presence of many convenience predicates is a signal that consumer code expects these exact helpers rather than reconstructing logic externally.
