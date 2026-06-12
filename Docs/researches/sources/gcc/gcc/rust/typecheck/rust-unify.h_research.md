# Research: sources/gcc/gcc/rust/typecheck/rust-unify.h

## Purpose
This header declares `Rust::Resolver::UnifyRules`, the public unification entry point used by GCC Rust type checking to reconcile two `TyTy` types. It exposes a single static `Resolve` operation, a static `commit` helper, and a family of internal `expect_*` routines that specialize unification by left-hand-side type kind.

## Important APIs/Data Structures
- `UnifyRules::Resolve(TyTy::TyWithLocation lhs, TyTy::TyWithLocation rhs, location_t locus, bool commit_flag, bool emit_error, bool infer, bool check_bounds, std::vector<CommitSite>&, std::vector<InferenceSite>&)`: top-level unification API. It takes both types with source locations plus flags controlling inference, bound checks, committing, and diagnostics.
- `InferenceSite`: records inference side effects. It stores the parameter reference ids and the generic/inference pair that was introduced so callers can track implicit inference-variable creation.
- `CommitSite`: records each attempted unification and the resolved type, regardless of whether commit propagation is later performed.
- `commit(TyTy::BaseType *base, TyTy::BaseType *other, TyTy::BaseType *resolved)`: post-resolution propagation hook that links reference sets and pushes resolved types back into the type-checking context.
- `expect_*` methods: one dispatcher target per major `TyTy::TypeKind`, including primitives, ADTs, callable forms, generics, placeholder/projection/object types, closures, opaque types, and const types.
- Internal state fields:
  - `lhs`/`rhs`: the current pair of types wrapped in `TyWithLocation`.
  - `commit_flag`, `emit_error`, `infer_flag`, `check_bounds_flag`: behavior switches carried through recursive calls.
  - `commits` and `infers`: caller-owned accumulation vectors.
  - `mappings` and `context`: shared compiler singletons from `Analysis::Mappings` and `TypeCheckContext`.

## Control Flow
The intended flow is `Resolve` -> construct `UnifyRules` -> `go()` -> dispatch into `expect_*`. Recursive structural comparisons are delegated through `resolve_subtype`, which re-enters `Resolve` with the same flags and accumulation vectors. Error emission is centralized through `emit_type_mismatch` and `emit_abi_mismatch`, while successful resolutions may be committed through `commit`.

## Dependencies
- `rust-tyty-util.h`: provides `TyWithLocation` and related type utilities used in the API surface.
- `rust-hir-type-check.h`: supplies `TypeCheckContext`.
- The declarations depend heavily on the `TyTy` hierarchy defined elsewhere, especially `BaseType`, `BaseGeneric`, `BaseConstType`, and the many concrete type nodes named in `expect_*`.
- GCC location machinery via `location_t`.

## Integration Points
- Called from Rust type checking wherever two types must be unified or subtype-checked.
- Feeds `TypeCheckContext` updates through `commit`, especially for inference variables and resolved implicit types.
- Couples to trait/generic handling through `ParamType`, `PlaceholderType`, `ProjectionType`, `DynamicObjectType`, and `OpaqueType`.
- The `commits`/`infers` side channels suggest upstream callers inspect or replay unification effects.

## Risks
- The API is pointer-heavy and mutability-heavy; callers must treat returned `BaseType*` ownership and later context mutation carefully.
- The large `expect_*` matrix makes behavioral consistency dependent on every type kind being handled symmetrically.
- `emit_error` and `commit_flag` are part of recursive state, so mistakes in propagation can cause duplicated diagnostics or missed commits.
- The header exposes many concrete `TyTy` classes directly, so any change to the type-system class graph has a direct impact on unification.

## Test/Build Signals
- Include guards use `RUST_UNIFY`.
- The file is purely declarative and should compile anywhere the `TyTy` hierarchy, HIR type-check context, and location types are available.
- The presence of explicit ABI mismatch and type mismatch emitters signals expected coverage from Rust type-checking regression tests, especially around functions, generics, and inference.
