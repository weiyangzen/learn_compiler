# Research: sources/gcc/gcc/rust/typecheck/rust-tyty-variance-analysis-private.h

## Purpose
Provides the internal data model and visitor scaffolding behind crate-wide variance analysis. It hides constraint terms, solver state, and reusable traversal templates behind the public facade in `rust-tyty-variance-analysis.h`.

## Important APIs/Data Structures
- `Term`: variance-expression tree with `CONST`, `REF`, and `TRANSFORM` forms.
- `Constraint`: links a `target_index` in the solution vector to a `Term`.
- `VarianceVisitorCtx<VARIANCE>`: abstract callback interface shared by multiple variance visitor modes.
- `VisitorBase<VARIANCE>`: generic `TyVisitor` that encodes type-position variance rules for references, pointers, tuples, ADTs, function pointers, projections, and regions.
- `GenericTyPerCrateCtx`: stores `solutions`, `constraints`, and `map_from_ty_orig_ref`.
- `GenericTyVisitorCtx`, `TyVisitorCtx`, and `FieldVisitorCtx`: specialized visitors for constraint generation, direct variance collection, and field free-region extraction.

## Control Flow
- `GenericTyVisitorCtx` walks ADT fields and emits `Constraint` objects into `GenericTyPerCrateCtx`.
- `TyVisitorCtx` reuses the same traversal rules to query variance/region positions for an already solved type.
- `FieldVisitorCtx` projects parent free regions into an instantiated field by tracking which parent regions belong to each type parameter.
- `VisitorBase` encodes key Rust variance rules: immutable references preserve variance, mutable positions are invariant, function parameters are contravariant, and generic args may be forced invariant for projections.

## Dependencies
- Includes the public variance header and `rust-tyty-visitor.h`.
- Depends on `SubstitutionRef`, `ParamType`, `Region`, `FreeRegions`, and the `TyTy` hierarchy.

## Integration Points
- The implementation file instantiates these types to build the solver and query pipelines.
- `TypeCheckContext` exposes only the public `CrateCtx`, keeping these internals private to the variance subsystem.

## Risks
- `Term` stores raw pointers in a union and allocates subterms with `new`, so solver lifetime management is manual and intentionally short-lived.
- Several branches use `rust_unreachable()`/`rust_sorry_at()` for unsupported kinds; extending `TyTy` requires corresponding variance rules.
- The field-region projection logic is index-heavy and depends on parameter ordering staying consistent with substitution layout.

## Test/Build Signals
- No tests or build scripts live here.
- Correctness is inferred from successful solver operation, debug output consistency, and downstream free-region/variance query behavior.
