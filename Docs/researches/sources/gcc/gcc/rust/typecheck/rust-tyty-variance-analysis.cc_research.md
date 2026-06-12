# Research: sources/gcc/gcc/rust/typecheck/rust-tyty-variance-analysis.cc

## Purpose
Implements the public variance-analysis API and the internal fixed-point solver that computes variance of ADT generic parameters and projects free regions out of instantiated types and fields.

## Important APIs/Data Structures
- `lookup_type(HirId)`: helper that resolves a stored `TyTy` node from `TypeCheckContext`.
- `CrateCtx`: forwards public calls to `GenericTyPerCrateCtx`.
- `Variance` operations:
  - `reverse()`
  - static/instance `join(...)`
  - `transform(...)`
  - `as_string()`
- `GenericTyPerCrateCtx`:
  - `process_type`, `solve`, `debug_print_solutions`
  - `lookup_type_index`, `evaluate`, `query_generic_variance`, `query_field_regions`, `query_type_regions`
- `GenericTyVisitorCtx`, `TyVisitorCtx`, and `FieldVisitorCtx` method implementations.
- `Term::make_ref` and `Term::make_transform`.

## Control Flow
- Constraint loading:
  - `CrateCtx::add_type_constraints()` forwards each `ADTType` to `GenericTyVisitorCtx::process_type()`.
  - The visitor reserves one solution slot per lifetime and type parameter, records the mapping from `orig_ref` to starting index, then visits each non-unit/non-numeric variant field covariantly.
- Solving:
  - `GenericTyPerCrateCtx::solve()` performs fixpoint iteration over `constraints`, evaluating each `Term` and joining it into the target solution until convergence.
  - Constant terms are applied eagerly at constraint-add time to avoid unnecessary dependency edges.
  - After convergence, temporary constraints are cleared.
- Querying:
  - `query_generic_variance()` slices the solution vector for a given ADT.
  - `query_type_regions()` uses `TyVisitorCtx` to gather regions and their variances from an arbitrary type.
  - `query_field_regions()` uses `FieldVisitorCtx` to map a parent ADT’s free regions into one specific field type.
- Traversal rules:
  - Generic args are transformed by the enclosing variance unless forced invariant.
  - Function pointer parameters are visited contravariantly and return types covariantly.
  - Early-bound regions become solution constraints; late-bound regions are ignored during field free-region extraction.

## Dependencies
- Includes `rust-tyty-variance-analysis-private.h` and `rust-hir-type-check.h`.
- Uses `Resolver::TypeCheckContext`, `ADTType`, `SubstitutionRef`, `Region`, `FreeRegions`, and debug/diagnostic helpers.

## Integration Points
- Exposed through `TypeCheckContext::get_variance_analysis_ctx()`.
- Feeds region extraction for later BIR/free-region logic and informs variance-aware subtyping around generic ADTs.
- Depends on previously stored `TyTy` nodes in the global context and on ADT substitution metadata.

## Risks
- `GenericTyPerCrateCtx::to_string(SolutionIndex)` appears to compute the display offset using `index - best.first` rather than subtracting the solution base index, which can skew debug output.
- `FieldVisitorCtx::collect_regions()` pushes region counts rather than cumulative end offsets into `type_param_ranges`, making the later `[i, i+1)` iteration logic fragile.
- The solver allocates `Term` nodes with `new` and never frees them individually; it assumes process-lifetime or batch-lifetime tolerance.
- Unsupported non-ADT generic types still trigger `rust_sorry_at()`.

## Test/Build Signals
- No local tests.
- Signals are stable variance debug output, correct query results for generic ADTs, and downstream success in region-sensitive analyses.
