# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-implitem.cc

## Purpose
`rust-hir-type-check-implitem.cc` implements type checking for items that live inside `extern` blocks and `impl` blocks. It builds typed representations for foreign statics/functions, inherent impl members, and trait-impl members, then validates impl members against the trait contract when applicable.

## Important APIs/Data Structures
- `TypeCheckTopLevelExternItem::Resolve` caches and types `HIR::ExternalItem` nodes.
- `TypeCheckImplItem::Resolve` types `HIR::ImplItem` nodes against a resolved `self` type plus generic substitution mappings.
- `TypeCheckImplItemWithTrait::Resolve` cross-checks an impl item against a `TyTy::TypeBoundPredicate` representing the implemented trait.
- Constructed outputs include `TyTy::FnType`, plain `TyTy::BaseType` aliases, and `TyTy::ProjectionType` for associated type aliases in trait impls.
- Shared state comes from `TypeCheckContext`, lifetime binders, `TyTy::RegionConstraints`, and substitution mappings.

## Control Flow
For extern items, `Resolve` first checks the context cache, then dispatches by visitor:
- extern statics resolve only their declared type;
- extern functions resolve generics, where-clauses, return type, synthetic parameter patterns, ABI/variadic flags, and register a `TyTy::FnType`;
- extern types currently emit `rust_sorry_at`.

For impl items, `TypeCheckImplItem::Resolve` enters an impl block context, visits the item, and exits. Function typing resolves method `self` handling, parameters, generics, return type, creates a `FnType`, pushes expected return type context, resolves the body with `TypeCheckExpr`, and coerces body type to the declared return type. Constants unify declared type and initializer type, with a special synthetic-const `FnType` wrapper for generic constants. Type aliases resolve the aliased type and associated where-clauses.

For trait impls, `TypeCheckImplItemWithTrait` first delegates normal impl-item typing, then looks up the matching trait item by name and kind, merges trait attributes into impl attributes, and checks type compatibility. Associated type impls additionally install a `TyTy::ProjectionType` and connect it back to the raw trait item. Missing or mismatched members emit trait-specific diagnostics such as `E0323` or `E0053`.

## Dependencies
- Base and visitor support from `rust-hir-type-check-base.h` and `rust-hir-visitor.h`.
- Expression, pattern, and type resolvers from `rust-hir-type-check-expr.h`, `rust-hir-type-check-pattern.h`, and `rust-hir-type-check-type.h`.
- Compatibility/unification helpers from `rust-type-util.h`.
- Canonical-path and name-resolution access through `rust-immutable-name-resolution-context.h`.
- Diagnostics via `rust-diagnostics.h`.

## Integration Points
This file is invoked by `TypeCheckItem` for impl blocks and by statement handling for extern blocks. Its outputs populate `TypeCheckContext` with function, constant, and alias types that later path resolution, trait probing, and expression checking rely on. Trait-impl validation feeds associated type/projection setup used by qualified path and associated item resolution.

## Risks
- `ExternalTypeItem` remains unsupported, so foreign type declarations are a deliberate gap.
- Method `self` synthesis depends on correctly modeling implicit self patterns and lifetimes; errors here would distort both call checking and borrow semantics.
- Generic constants are modeled as synthetic `FnType`s, which is pragmatic but non-obvious and could surprise later consumers if they assume constants are never callable-shaped.
- Trait compatibility is name- and kind-based; subtle mismatches in substitutions, region constraints, or projection handling will surface only after several layers of indirection.

## Test/Build Signals
The file embeds concrete Rust diagnostic codes and messages (`E0045`, `E0323`, `E0053`), which indicates active alignment with Rust frontend behavior. It also references a known open issue for foreign parameter pattern checking (`gccrs` issue 995), signaling intentionally incomplete validation rather than accidental omission.
