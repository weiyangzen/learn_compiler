# Research: sources/gcc/gcc/rust/typecheck/rust-substitution-mapper.cc

## Purpose
`rust-substitution-mapper.cc` implements the concrete substitution machinery that instantiates generic TyTy nodes from explicit generic arguments, inferred arguments, or an already-existing concrete instantiation. It is the main bridge between generic definitions and receiver-specific concrete types.

## Important APIs/Data Structures
- `SubstMapper::Resolve(...)` applies HIR generic arguments and lifetime regions to a generic-capable TyTy node.
- `SubstMapper::InferSubst(...)` requests inferred substitutions instead of explicit arguments.
- `SubstMapperInternal::Resolve(...)` applies a prebuilt `TyTy::SubstitutionArgumentMappings` directly to a TyTy node.
- `SubstMapperFromExisting::Resolve(...)` replays substitutions from a concrete type onto another receiver of the same kind.
- `GetUsedSubstArgs::From(...)` extracts substitution arguments already embedded in a TyTy node.
- Supported primary targets are `TyTy::FnType`, `ADTType`, `PlaceholderType`, `ProjectionType`, and `ClosureType`, with recursive handling for tuple/reference/pointer/array/slice/fn-ptr and param-bearing forms.

## Control Flow
`SubstMapper::Resolve` first validates that the base type supports generic arguments. If not, it emits `E0109` and returns the original type. Otherwise it visits the type:
- with no explicit args, it asks the type to infer substitutions at the given locus;
- with explicit args, it builds mappings via `get_mappings_from_generic_args` and delegates to the type’s `handle_substitions`.

`SubstMapperInternal::Resolve` takes already computed substitution mappings, applies them through visitor dispatch, and then inserts the resulting implicit types into `TypeCheckContext` if needed. It adjusts mappings for the current item, supports trait-item mode fallbacks, and clones primitive/error-like types directly.

`SubstMapperFromExisting` assumes a substituted concrete type and reapplies its substitution arguments to another receiver with the same outer kind. `GetUsedSubstArgs` performs the reverse direction by reading substitution arguments back out of function/ADT/closure types.

## Dependencies
- TyTy visitor APIs and substitution-capable type implementations.
- `TypeCheckContext` for inserting newly created implicit substituted types.
- HIR generic arguments and source locations for diagnostics.

## Integration Points
Path/type/expression resolution uses this file whenever a segment carries explicit generics or when inference must instantiate a generic definition. Impl-item and associated-type logic also rely on the internal mapper to align trait and impl substitutions.

## Risks
- The implementation assumes only a subset of TyTy kinds legally accept generic arguments; an incorrect caller can get `E0109` or, worse, reach an unreachable visitor path.
- Trait-item mode inside `SubstMapperInternal` is a special-case escape hatch for associated items; that branch is subtle and likely to be a source of edge-case bugs.
- Inserting substituted implicit types back into the global context is convenient but means substitution has side effects beyond returning a new pointer.

## Test/Build Signals
`E0109` emission gives a direct negative-path test signal for illegal generic arguments. The presence of `SubstMapperFromExisting` and `GetUsedSubstArgs` also suggests downstream tests around associated items, receiver matching, and reused instantiations depend on these helpers rather than on ad hoc substitution logic.
