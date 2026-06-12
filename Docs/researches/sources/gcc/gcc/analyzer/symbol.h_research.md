# Research: sources/gcc/gcc/analyzer/symbol.h

## Purpose
Defines `ana::symbol`, the minimal shared base for analyzer symbols that need deterministic identity and a precomputed complexity metric. The file is intentionally narrow: it gives `svalue` and region-like entities a common interface for retrieving complexity and a numeric ID used for stable ordering in dumps and comparisons.

## Important APIs/data structures
- `class symbol`
- `typedef unsigned id_t`
- `const complexity &get_complexity () const`
- `id_t get_id () const`
- `static int cmp_ids (const symbol *s1, const symbol *s2)`
- Private state: `complexity m_complexity`, `id_t m_id`

## Control flow
The header contains no algorithmic control flow. Construction stores complexity and ID, and consumers later read them via trivial accessors. Ordering logic is deferred to `cmp_ids` in the implementation file.

## Dependencies
- Includes `analyzer/complexity.h`
- Lives in namespace `ana`
- Exposes `complexity` as an embedded value, so callers depend on complexity being cheap to copy and semantically stable

## Integration points
- Used as the base class for `svalue` in `svalue.h`
- Intended for deterministic sorting and dumping across analyzer internals
- Gives higher-level managers a uniform way to compare or rank symbolic objects without knowing subclass details

## Risks
- The type only guarantees ID-based ordering, not semantic ordering; users must not infer equivalence from `cmp_ids`
- Because `m_id` is documented as “for deterministic sorting at this stage,” code that persists or cross-correlates IDs across runs would be fragile
- Complexity is stored eagerly, so stale or inconsistent complexity calculations in subclasses would propagate silently

## Test/build signals
- Header-only declaration file guarded by `GCC_ANALYZER_SYMBOL_H`
- No selftests or assertions appear here beyond constructor typing
- Build sensitivity is low: failures would typically come from mismatched `complexity` API or downstream subclasses misusing the protected constructor
