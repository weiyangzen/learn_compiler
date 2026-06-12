# Research: sources/gcc/gcc/rust/typecheck/rust-type-util.h

## Purpose
`rust-type-util.h` declares shared helper functions for type lookup, compatibility checking, unification, coercion, casts, and associated-impl lookup across the Rust type checker.

## Important APIs/Data Structures
- `query_type`
- `types_compatable`
- `unify_site`
- `unify_site_and`
- `coercion_site`
- `try_coercion`
- `cast_site`
- `lookup_associated_impl_block`

All APIs operate on `TyTy::BaseType*`, `TyTy::TyWithLocation`, compiler ids, and source locations rather than on HIR visitors directly.

## Control Flow
The header defines a layered utility surface:
- lookup helpers materialize or fetch types from ids;
- compatibility/unification helpers reconcile types with different commit/error policies;
- coercion and cast helpers build on those reconciliation primitives while also tracking language-specific adjustments;
- associated-impl lookup bridges from predicates and receiver types to concrete `AssociatedImplTrait` instances.

## Dependencies
- Mapping/common id types from `rust-mapping-common.h`.
- Core TyTy types from `rust-tyty.h`.

## Integration Points
This header is included across expression, item, impl-item, pattern, statement, struct-expression, and type-resolution code. It is the smallest common denominator for “make these two types agree” and “turn this id into a type.”

## Risks
- The API is low-level and pointer-heavy, so misuse can be semantically valid at compile time but logically wrong at runtime.
- `types_compatable` is intentionally spelled as in the source; downstream code must use the existing name rather than a corrected alias.
- Several helpers hide substantial side effects such as context updates and adjustment recording, which are not obvious from the signatures alone.

## Test/Build Signals
The broad inclusion footprint and presence of both pure-checking and side-effecting helpers are strong indicators that these functions are on critical execution paths. Regressions here would surface across many unrelated language-feature tests rather than in a narrow area.
