# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-item.cc

## Purpose
`rust-hir-type-check-item.cc` is the top-level item resolver for Rust HIR items. It turns modules, functions, ADTs, statics, constants, impl blocks, traits, and extern crates into TyTy entries, populates the global type-check context, and triggers trait/impl validation for item-level constructs.

## Important APIs/Data Structures
- `TypeCheckItem::Resolve(HIR::Item&)` is the standard item entry point with caching through `TypeCheckContext`.
- `ResolveImplItem`, `ResolveImplBlockSelf`, and `ResolveImplBlockSelfWithInference` support downstream impl probing and associated-item resolution.
- ADT construction uses `TyTy::ADTType`, `TyTy::VariantDef`, and `TyTy::StructFieldType`.
- Function typing produces `TyTy::FnType` plus pushed return-type context.
- Trait/impl handling depends on `TraitReference`, `TyTy::TypeBoundPredicate`, `AssociatedImplTrait`, substitution mappings, and region constraints.

## Control Flow
Resolution starts by cache lookup, then HIR visitor dispatch.
- Type aliases resolve the aliased type and where-clause region constraints.
- Structs, tuple structs, enums, and unions resolve generics and where clauses, build field/variant metadata, parse `#[repr(...)]`, insert the resulting `ADTType`, and feed variance analysis.
- Statics and constants resolve declared types and initializer expressions, then coerce or unify them.
- Functions resolve generics, where clauses, parameter types/patterns, return type, register a `FnType`, type-check the body with `TypeCheckExpr`, reject `_` placeholders in item signatures (`E0121`), and coerce the body to the declared return type.
- Modules recursively resolve child items.
- Traits resolve through `TraitResolver` and are represented here as `TyTy::DynamicObjectType` seeded with a regular bound predicate.
- Extern blocks delegate to `TypeCheckTopLevelExternItem`.
- Extern crates recurse into another crate’s HIR after temporarily switching the current crate number.
- Impl blocks resolve trait references, substitutions, self type, each impl item, then validate the impl block against the trait contract and register associated impl mappings.

`ResolveImplBlockSelfWithInference` is a specialized path for probe-based lookup: it resolves impl generics, synthesizes inference vars for unsubstituted parameters, applies substitutions with `SubstMapperInternal`, and returns a self type suitable for unification against a receiver.

## Dependencies
- ADT support from enum-item/type-check helpers.
- Impl-item typing from `rust-hir-type-check-implitem.h`.
- Expression, pattern, and type visitors from sibling type-check units.
- Trait resolution from `rust-hir-trait-resolve.h`.
- Substitution machinery from `rust-substitution-mapper.h`.
- Shared utility functions such as `coercion_site`, `unify_site`, and `check_for_unconstrained` from `rust-type-util.h` and the base layer.

## Integration Points
This file is effectively the hub of item-level typing. `TypeResolution::Resolve` calls it across the crate, `query_type` routes unresolved HIR ids back into it, and path/expression/type checking later consume the cached TyTy objects it installs. Impl validation also seeds `TypeCheckContext` with associated trait impl metadata used by associated type lookup and trait probing.

## Risks
- Item resolution is recursive and query-driven, so cycle handling depends on `TypeCheckContext` query-in-progress guards; mistakes can cause silent failures or incomplete types.
- Trait impl validation has to balance early erroring with continued progress; the file explicitly avoids erroring in some predicate-construction paths to match tests like `traits2.rs`.
- Extern crate recursion changes the active crate number temporarily; incorrect restoration would corrupt cross-crate lookups.
- `ResolveImplBlockSelfWithInference` manufactures inference variables and manually propagates bounds, so subtle substitution bugs here would ripple into method/path resolution.

## Test/Build Signals
The implementation carries explicit Rust diagnostic codes such as `E0121`, `E0046`, and `E0574`, and references a concrete testsuite file (`gcc/testsuite/rust/compile/traits2.rs`). Variance analysis hooks and `OverlappingImplItemPass` dependencies also show this code is part of a broader frontend validation pipeline rather than a standalone parser pass.
