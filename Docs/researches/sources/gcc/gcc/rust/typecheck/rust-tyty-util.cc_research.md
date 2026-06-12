# Research: sources/gcc/gcc/rust/typecheck/rust-tyty-util.cc

## Purpose
Implements the small utility layer declared in `rust-tyty-util.h`: lookup-backed type variables, implicit inference-variable creation, and `(type, location)` pairing helpers used by coercion and unification code.

## Important APIs/Data Structures
- `TyVar::TyVar(HirId)`: validates that the referenced type exists in `Resolver::TypeCheckContext`.
- `TyVar::get_tyty()`: resolves the stored `HirId` back to `BaseType*`.
- `TyVar::get_implicit_infer_var(...)`: allocates an `InferType`, inserts it into the type-check context, and records its source location in `Analysis::Mappings`.
- `TyVar::get_implicit_const_infer_var(...)`: similarly creates a `ConstInferType`, optionally reusing an inferred underlying type.
- `TyVar::subst_covariant_var(...)`: chooses whether a substituted field should point at `subst->get_ref()` or `subst->get_ty_ref()` to preserve parameter/reference identity.
- `TyVar::clone()` and `monomorphized_clone()` duplicate underlying types, with the latter allocating a fresh `HirId` and reinserting the clone into the context.
- `TyWithLocation` constructors either take an explicit locus or derive it from `Analysis::Mappings`.

## Control Flow
- All `TyVar` resolution goes through the singleton `Resolver::TypeCheckContext`.
- Implicit inference helpers first allocate new IDs from `Analysis::Mappings`, then instantiate `InferType`/`ConstInferType`, insert them into the context, and finally return a `TyVar` wrapper.
- `monomorphized_clone()` clones the current underlying type, assigns a fresh `HirId`, and inserts it with an `UNKNOWN_NODEID` mapping so later code can resolve it like any other type.
- `subst_covariant_var()` special-cases `PARAM` types to avoid collapsing unresolved generic references too early during substitution.

## Dependencies
- Includes `rust-hir-type-check.h` for `TypeCheckContext`, `rust-mapping-common.h`/`rust-system.h` for mappings and support macros, and `rust-tyty.h` for `InferType`, `ConstInferType`, and the core hierarchy.

## Integration Points
- Container types in `rust-tyty.cc` store tuple fields, reference bases, array elements, and function parameters as `TyVar`.
- Substitution and monomorphization code rely on `monomorphized_clone()` and `subst_covariant_var()` to preserve variance-sensitive identity.
- Coercion/unification helpers receive `TyWithLocation` wrappers to emit source-accurate diagnostics.

## Risks
- `TyVar::TyVar` silently accepts missing/error entries by returning early; callers only notice later when `get_tyty()` returns null.
- `monomorphized_clone()` inserts clones with synthetic node/def IDs, so downstream code must tolerate partially synthetic mapping metadata.
- `subst_covariant_var()` embeds nuanced generic-identity policy in one helper; mistakes here would distort substitution sharing across the type system.

## Test/Build Signals
- No direct tests in this file.
- Signals come from stable inference variable creation, correct diagnostic locations, and successful monomorphization/substitution of composite types.
