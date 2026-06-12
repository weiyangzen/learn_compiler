# Research: sources/gcc/gcc/rust/typecheck/rust-tyty-variance-analysis.h

## Purpose
Publishes the crate-level variance analysis API used to compute generic parameter variance and region projections for Rust ADTs.

## Important APIs/Data Structures
- `VarianceAnalysis::CrateCtx`: facade over a hidden `GenericTyPerCrateCtx`.
- `CrateCtx` operations: `add_type_constraints`, `solve`, `query_generic_variance`, `query_type_variances`, `query_type_regions`, and `query_field_regions`.
- Free helper `query_field_regions(...)` returns index positions for regions.
- `Variance`: semilattice value with `bivariant`, `covariant`, `contravariant`, `invariant`, plus `reverse`, `join`, `transform`, and `as_string`.

## Control Flow
- Clients register `ADTType` constraints into `CrateCtx`, call `solve()` once constraints are loaded, then issue queries over ADTs or field bodies.
- Variance composition is modeled explicitly through `Variance::transform`, which downstream visitors use when traversing nested types.

## Dependencies
- Includes `rust-tyty.h` for the type hierarchy and `<rust-bir-free-region.h>` for `FreeRegions`.
- Uses `std::unique_ptr`, `std::vector`, and `Region`.

## Integration Points
- `Resolver::TypeCheckContext` owns a `VarianceAnalysis::CrateCtx` instance and exposes it to the rest of the type checker.
- Substitution-bearing types and free-region/BIR construction depend on the query APIs.

## Risks
- Query methods assume the underlying private context has already been populated and solved in the right order.
- Variance semantics are exposed as value operations; mistakes in callers composing or querying them will silently affect subtyping behavior.

## Test/Build Signals
- No direct tests in the header.
- Effective signals come from variance-sensitive borrow checking, region extraction, and ADT generic subtyping behavior.
