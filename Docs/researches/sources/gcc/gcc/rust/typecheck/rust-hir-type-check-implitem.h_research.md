# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-implitem.h

## Purpose
`rust-hir-type-check-implitem.h` declares the visitor classes that type-check members of `extern` blocks and `impl` blocks. It separates plain impl-item typing from trait-aware impl-item validation.

## Important APIs/Data Structures
- `TypeCheckTopLevelExternItem` exposes `Resolve(HIR::ExternalItem&, const HIR::ExternBlock&)`.
- `TypeCheckImplItem` exposes `Resolve(HIR::ImplBlock&, HIR::ImplItem&, TyTy::BaseType*, std::vector<TyTy::SubstitutionParamMapping>)`.
- `TypeCheckImplItemWithTrait` exposes `Resolve(...)` returning `TyTy::TypeBoundPredicateItem`, which is richer than a raw type because it carries trait-item linkage.
- Shared fields include the enclosing `HIR::ImplBlock`, resolved `self` type, substitution mappings, and `TyTy::RegionConstraints`.
- The trait-aware class also keeps a `TyTy::TypeBoundPredicate& trait_reference` and a `resolved_trait_item`.

## Control Flow
The header describes a two-phase design:
1. `TypeCheckImplItem` resolves the impl member into TyTy form and inserts it into context.
2. `TypeCheckImplItemWithTrait` revisits the same HIR item in the presence of a trait predicate to validate membership, merge attributes, and materialize associated item bindings.

Extern items have their own small visitor because they need ABI-sensitive behavior distinct from ordinary item resolution.

## Dependencies
- `TypeCheckBase` for shared context/unification/substitution support.
- `HIR::HIRExternalItemVisitor` and `HIR::HIRImplVisitor` for visitor dispatch.
- TyTy substitution and predicate types through the included base headers.

## Integration Points
`TypeCheckItem` uses these declarations when resolving `extern` blocks and impl blocks. `rust-type-util.cc` may also route query resolution into `TypeCheckTopLevelExternItem` and impl-item resolution. The trait-aware resolver is central to establishing associated item metadata that path/type resolution consumes later.

## Risks
- The API passes substitution vectors by value, so implementations must be careful about ownership and cloning semantics when extending them with method/type-specific generics.
- `TypeCheckImplItemWithTrait` assumes it is only constructed for real trait impl blocks; misuse is guarded by an internal assertion rather than a more forgiving API.
- The header exposes mutable attribute merging behavior, which means trait metadata can intentionally rewrite impl-item attributes and must stay synchronized with Rust semantics.

## Test/Build Signals
There are no tests or build rules here, but the class split itself is a strong maintenance signal: inherent impl typing and trait impl validation are expected to be tested separately, and the return types (`TyTy::BaseType*` vs `TyTy::TypeBoundPredicateItem`) encode that distinction in the API.
