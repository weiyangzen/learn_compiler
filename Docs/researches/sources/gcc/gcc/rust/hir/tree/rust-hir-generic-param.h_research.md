# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-generic-param.h

## Purpose
`rust-hir-generic-param.h` declares the HIR abstraction for Rust generic parameters. It models the common interface for type, lifetime, and const generic parameters and provides concrete declarations for `LifetimeParam` and `ConstGenericParam`.

## Important APIs/Data Structures
`GenericParam` is the abstract base and derives from `FullVisitable`. It defines the `GenericKind` enum (`TYPE`, `LIFETIME`, `CONST`), a stored `Analysis::NodeMapping`, access to outer attributes, cloning via `clone_generic_param`, string/debug rendering, and a required `get_locus`. This base is the polymorphic contract used by higher-level item/function/type declarations.

`LifetimeParam` adds a `Lifetime`, inline `std::vector<Lifetime>` bounds, outer attributes, and source location. It exposes mutable access to bounds and attributes plus helper predicates like `has_lifetime_bounds`. `ConstGenericParam` adds a name, owned `Type`, optional owned default `Expr`, and location. It exposes `has_default_expression`, name/type/default accessors, and a clone override. Both subclasses provide covariant clone hooks and visitor entry points.

## Control Flow
The header defines interface-level control flow through virtual methods. Callers interact with `GenericParam` polymorphically, inspect `get_kind`, and branch into subtype-specific logic when needed. Ownership flow is explicit: cloning returns `unique_ptr<GenericParam>`, while concrete nodes own their child `Type`/`Expr` objects directly. The use of non-const mutable accessors suggests later passes may rewrite generic parameter state in place.

## Dependencies
The file includes `rust-hir-visitable.h` and `rust-hir-bound.h`. Through those, it depends on visitor interfaces, `Lifetime`, `TypeParamBound`, `Type`, `Expr`, `AST::AttrVec`, and mapping/location infrastructure. The header is narrower than `rust-hir-item.h`, which is appropriate because it is intended as the reusable generic-parameter contract.

## Integration Points
This hierarchy integrates directly into item declarations such as functions, traits, impls, enums, structs, and type aliases that carry generic parameter lists. The `FullVisitable` base ties these nodes into whole-HIR traversals. `Analysis::NodeMapping` makes each parameter usable by later analysis passes, while stringification supports diagnostics or dumpers.

## Risks
The interface mixes value-like parameters (`LifetimeParam`) and owner-heavy parameters (`ConstGenericParam`) under one base, so consumers need to understand subtype semantics before mutating them. `LifetimeParam::has_outer_attribute` uses `outer_attrs.size () > 1`, which is unusual and may be an off-by-one policy bug if a single outer attribute should count as present. The mutable accessors and raw assumption that `type` or `default_expression` exists when queried also push correctness checks to callers.

## Test/Build Signals
This is a declaration header with no direct tests. Its build role is foundational for any HIR node that stores generics. The standard include guard, pure-virtual base contract, and pervasive clone API indicate it is expected to be widely instantiated across the frontend and validated mainly by successful compilation and visitor integration.
