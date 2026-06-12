# Research: sources/gcc/gcc/rust/typecheck/rust-tyty-util.h

## Purpose
Declares small utility wrappers used throughout Rust type checking: `TyVar` for context-backed type references and `TyWithLocation` for pairing a type with a source location.

## Important APIs/Data Structures
- `TyVar`: wraps a `HirId ref` pointing into `Resolver::TypeCheckContext`.
- `TyVar` APIs: `get_tyty`, `clone`, `monomorphized_clone`, `get_implicit_infer_var`, `get_implicit_const_infer_var`, and `subst_covariant_var`.
- `TyWithLocation`: immutable pair of `BaseType*` and `location_t`, with constructors that either accept an explicit location or derive one from mappings.

## Control Flow
- `TyVar` is a lazy indirection layer: users hold a `HirId`, then resolve it through `get_tyty()` when needed.
- Implicit inference variable factories create new type entries in the global type-check context and return them as `TyVar`.
- `TyWithLocation` is passed into coercion/unification helpers so diagnostics can use the right locus.

## Dependencies
- Includes `rust-hir-map.h` for `HirId`/location-related types and forward-declares `BaseType` and `ConstType`.

## Integration Points
- Substitution, monomorphization, and many `TyTy` container types store fields as `TyVar`.
- Expression/type unification utilities consume `TyWithLocation`.

## Risks
- `TyVar` assumes the referenced type remains present in `TypeCheckContext`; stale or cleared entries degrade into null lookups.
- Because `TyVar` is only an ID wrapper, misuse can hide ownership/lifetime issues around the underlying `BaseType`.

## Test/Build Signals
- No standalone tests.
- Compiler stability depends on correct insertion/lookup of implicit inference types and accurate source locations in diagnostics.
