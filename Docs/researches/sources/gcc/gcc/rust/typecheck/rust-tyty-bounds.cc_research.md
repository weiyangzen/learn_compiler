# Research: sources/gcc/gcc/rust/typecheck/rust-tyty-bounds.cc

## Purpose
Implements trait-bound probing and the concrete `TyTy::TypeBoundPredicate` model used to represent, apply, compare, and validate Rust trait bounds, including associated types and supertraits.

## Important APIs/Data Structures
- `Resolver::TypeBoundsProbe`: scans impl blocks and builtin/auto traits to determine which bounds a receiver type satisfies.
- `TypeCheckBase::get_predicate_from_bound(...)`: converts a HIR trait path into a cached `TypeBoundPredicate`, handling generic args, associated self, function-trait sugar, and supertrait mode.
- `TyTy::TypeBoundPredicate`: a `SubstitutionRef` subclass holding a trait `DefId`, polarity, locus, supertraits, and substitution arguments.
- `TypeBoundPredicateItem`: wraps a trait item reference together with its parent bound.
- `TypeBoundsMappings`: container attached to types for their specified bounds.

## Control Flow
- Bound probing:
  - `TypeBoundsProbe::scan()` iterates all impl blocks from `Analysis::Mappings`.
  - `process_impl_block()` filters trait impls, resolves the impl trait, queries the impl self type, and keeps candidates whose self type is compatible with the receiver.
  - A second pass resolves retained trait paths into `TraitReference` objects.
  - Builtin marker/auto traits are appended based on the receiver’s destructured `TypeKind`.
- Bound construction from HIR:
  - Checks the predicate cache in `TypeCheckContext`.
  - Resolves the trait path to a `TraitReference`.
  - Normalizes generic arguments, including special handling for function-trait syntax by synthesizing tuple input args and `fn_once_output` bindings.
  - Optionally injects associated `Self` as the first type argument.
  - Applies explicit or required generic arguments and caches the finished predicate.
- Predicate application:
  - `apply_generic_arguments()` converts HIR generic args into `SubstitutionArgumentMappings`.
  - `apply_argument_mappings()` fills substitution params, applies associated type bindings, and recursively updates supertraits.
  - `handle_substitions()` remaps predicate params through another substitution environment, primarily for higher-ranked/impl use.
- Validation/query:
  - `lookup_associated_item()` searches the trait and recursively its supertraits.
  - `TypeBoundPredicateItem::get_tyty_for_receiver()` substitutes the receiver into non-associated-type trait items.
  - `validate_type_implements_this()` probes the receiver’s realized bounds.
  - `validate_type_implements_super_traits()` emits `E0277` if required supertraits are missing.

## Dependencies
- Includes HIR trait/type-bound declarations and resolvers, `rust-substitution-mapper.h`, and `rust-type-util.h`.
- Depends on `Resolver::TraitResolver`, `TypeCheckContext`, `TypeCheckType`, `TypeCheckExpr`, `Resolver::types_compatable`, and substitution utilities.

## Integration Points
- `BaseType::satisfies_bound()` in `rust-tyty.cc` uses `TypeBoundsProbe` and `TypeBoundPredicate`.
- Trait object handling, impl validation, associated type projection, and generic bound checking all depend on this file.
- Substitution logic reuses `TypeBoundPredicate` as a trait-specific `SubstitutionRef`.

## Risks
- Marker trait assembly currently adds `Sized` even for `SLICE`, `STR`, `ADT`, and `TUPLE` with FIXME notes, so builtin-bound semantics are incomplete.
- Copy constructors for substitution-bearing bound objects duplicate cloned arguments manually; comments elsewhere note this area is unsafe.
- Supertrait recursion and associated binding mutation are stateful, so reused predicate instances can carry prior projection state unless cleared by callers.
- Some diagnostic paths rely on trait/lang-item availability and will hard-assert if required items are missing.

## Test/Build Signals
- No direct tests.
- Signals include correct trait-bound diagnostics (`E0229`, `E0277`, `E0632`), successful trait path normalization, and correct associated type lookup/substitution.
