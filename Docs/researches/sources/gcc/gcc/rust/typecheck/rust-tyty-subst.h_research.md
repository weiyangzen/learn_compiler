# Research: sources/gcc/gcc/rust/typecheck/rust-tyty-subst.h

## Purpose
Declares the generic substitution framework shared by ADTs, functions, projections, and trait bounds. It models generic parameters, bound arguments, region arguments, and the algorithms for turning HIR generic syntax into type substitutions.

## Important APIs/Data Structures
- `RegionConstraints`: stores `'a: 'b` and `T: 'a` relationships.
- `SubstitutionParamMapping`: pairs a HIR generic parameter with its `BaseGeneric` type/const representation and exposes `fill_param_ty`, `override_context`, default-type support, and substitution-state queries.
- `RegionParamList`: fixed-size region argument list with `from_subst(...)` helper that fills omitted lifetimes with anonymous regions.
- `SubstitutionArg`: one resolved mapping from a parameter slot to a concrete or inferred `BaseType`.
- `SubstitutionArgumentMappings`: owns vectors of `SubstitutionArg`, associated-type binding arguments, regions, a locus, and an optional parameter-substitution callback.
- `SubstitutionRef`: abstract base class embedded in substitution-bearing `TyTy` nodes and trait bounds. Provides argument counting, cloning, generic-arg mapping, receiver adjustment, inference-variable synthesis, higher-ranked-bound preparation, and monomorphization hooks.

## Control Flow
- Callers derive `SubstitutionRef` and implement `handle_substitions(...)` for their concrete type form.
- Generic argument processing flows through `get_mappings_from_generic_args(...)`, then `handle_substitions(...)`, then optionally `monomorphize()`.
- Substitution state distinguishes declared params (`substitutions`) from actually used arguments (`used_arguments`) and region constraints.
- The header also defines the API for inherited argument adjustment (`adjust_mappings_for_this`) and receiver-derived `Self` mapping resolution.

## Dependencies
- Includes `rust-system.h`, `rust-location.h`, `rust-hir-full-decls.h`, `rust-tyty-region.h`, `rust-ast.h`, and `optional.h`.
- Uses HIR generic parameter classes, `BaseType`, `BaseGeneric`, `ParamType`, `TypeBoundPredicateItem`, `Region`, and STL containers/functionals.

## Integration Points
- `ADTType`, `FnType`, `ProjectionType`, and `TypeBoundPredicate` all inherit from `SubstitutionRef`.
- HIR generic argument parsing, const-generic checking, trait item binding, and associated type projection all use these declarations.

## Risks
- The API is stateful and pointer-heavy; callers must keep `BaseGeneric` and `BaseType` lifetimes coherent across copies and substitutions.
- There are overlapping methods (`needs_substitution` and `need_substitution`) on `SubstitutionParamMapping`, which can confuse maintenance.
- Region handling is coupled to position/order, so any parameter-order mismatch will corrupt lifetime substitution.

## Test/Build Signals
- No direct tests here.
- Correctness shows up through successful generic instantiation, const-generic coercion, associated-type bindings, and monomorphization across the type system.
