# Research: sources/gcc/gcc/rust/typecheck/rust-hir-trait-reference.cc

## Purpose
This file implements the value semantics and lookup behavior of resolved trait references and trait-item references.

## Important APIs/data structures
- `TraitItemReference::get_tyty()` dispatches to item-kind-specific type extraction.
- `TraitReference` copy/assignment logic deep-clones substitution mappings.
- Lookup helpers cover by-name, by-kind, by-HIR-item, and recursive super-trait search.
- `AssociatedImplTrait` accessor methods expose the linked predicate, impl block, and self type.

## Control flow
- `get_tyty()` switches on `TraitItemType` and derives the current type from the underlying HIR node.
- `TraitReference::on_resolved()` resolves associated types before other items, avoiding cyclic self-reference issues.
- `clear_associated_types()` and `clear_associated_type_projections()` walk only associated-type items and reset placeholder state.
- `is_object_safe(...)` checks super traits and individual items, aggregating their loci into one diagnostic when needed.
- `satisfies_bound(...)` recursively traverses super traits to test bound inclusion.

## Dependencies
- This file mostly depends on declarations from its header and `TyTy` behavior exposed through those declarations.

## Integration points
- Used pervasively by trait probing and resolution code.
- Its `is_object_safe` and lookup behavior directly influence dyn-trait coercions, method lookup on traits, and trait-bound reasoning.

## Risks
- Object-safety checking is deliberately shallow for functions, currently treating "is a method" as the key property.
- Super-trait lookup is recursive and assumes trait graphs were already cycle-checked elsewhere.
- Error nodes and null `hir_trait_ref` act as sentinels; misuse can hide earlier resolution failures.

## Test/build signals
- Good signals include recursive super-trait item lookup, correct object-safety rejection, and stable behavior when copying/moving trait references.
