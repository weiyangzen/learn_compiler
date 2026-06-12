# Research: sources/gcc/gcc/rust/typecheck/rust-type-util.cc

## Purpose
`rust-type-util.cc` implements shared type-checking utilities: lazy type queries by HIR id, compatibility checks, unification, coercion, casts, and associated impl lookup. It is the operational glue that many visitors use instead of embedding low-level inference and lookup rules themselves.

## Important APIs/Data Structures
- `query_type(HirId, TyTy::BaseType**)` lazily resolves an item/impl item/extern item/enum item/impl self type by id.
- `types_compatable(...)` checks whether two types can unify, optionally checking bounds.
- `unify_site(...)` and `unify_site_and(...)` drive `UnifyRules::Resolve`, with the latter exposing knobs for error emission, commit behavior, inference-var creation, cleanup, and bound checking.
- `coercion_site(...)` and `try_coercion(...)` use `TypeCoercionRules`.
- `cast_site(...)` uses `TypeCastRules`.
- `lookup_associated_impl_block(...)` searches `TypeBoundsProbe` results and matches them against registered `AssociatedImplTrait` instances.

## Control Flow
`query_type` first checks the `TypeCheckContext` cache and query-in-progress guard. It then tries resolution in a specific order:
1. enum item via parent enum resolution;
2. ordinary item via `TypeCheckItem::Resolve`;
3. impl item via `TypeCheckItem::ResolveImplItem`;
4. impl block “type” via `ResolveImplBlockSelf`, with an extra guard against recursive self lookup;
5. extern item via `TypeCheckTopLevelExternItem`.
If no path works, it logs a debug message and returns failure.

Unification helpers wrap `UnifyRules::Resolve` with different policies. `unify_site` is the simpler committing form. `unify_site_and` can defer commits, clean up temporary inference variables, and selectively emit errors. `coercion_site` first attempts autoderef-aware coercion, then unifies the coerced receiver with the expected type and records autoderef adjustments in context. `cast_site` similarly performs a cast, then unifies the cast result with the target type and records cast autoderef adjustments.

`lookup_associated_impl_block` filters probed type bounds down to associated impl traits matching a specific bound predicate. If multiple matches remain and the receiver is an integral or float inference variable, it prefers default builtins (`i32` or `f64`) to break ambiguity; otherwise it can report ambiguity through an out-parameter.

## Dependencies
- Lazy item resolution through `TypeCheckItem` and `TypeCheckTopLevelExternItem`.
- Shared type-check context from `rust-hir-type-check.h`.
- Unification, coercion, and cast engines from `rust-unify.h`, `rust-coercion.h`, and `rust-casts.h`.
- Trait-bound probing from `rust-hir-type-bounds.h`.
- Name-resolution access for impl self recursion avoidance.

## Integration Points
Nearly every other file in this subset calls into these utilities. They are the common runtime for resolving referenced item types, reconciling declared vs inferred types, recording adjustment mappings, and finding concrete impls for associated items and overloaded behavior.

## Risks
- `query_type` is central to lazy recursion breaking; any mismatch between query markers and resolver completion can cause hard-to-debug missing-type failures.
- Cleanup in `unify_site_and` intentionally avoids deleting some inference vars because results may still point at them, which is safe but fragile.
- Defaulting ambiguous associated impl lookups to `i32`/`f64` for certain inference vars is semantically convenient but embeds policy in a utility layer, making unexpected behavior harder to localize.

## Test/Build Signals
This file exposes strong dynamic behavior signals: autoderef adjustment recording, cast adjustment recording, and defaulting behavior for inference vars all directly affect downstream compilation. Debug logging and the explicit query ordering also indicate this is a hotspot when diagnosing frontend regressions.
