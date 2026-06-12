# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-trait-bound.h

## Purpose
This header defines the concrete HIR node for a trait bound, the `TypeParamBound` form used in `impl Trait`, trait objects, generic constraints, and where clauses.

## Important APIs/Data Structures
`TraitBound` stores whether the bound was parenthesized, the bound polarity, any `for<'a>` lifetime parameters, the underlying `TypePath`, source location, and `Analysis::NodeMapping`.
Key APIs are `has_for_lifetimes`, `to_string`, `to_debug_string`, `get_locus`, `accept_vis`, `get_mappings`, `get_for_lifetimes`, `get_in_parens`, `get_polarity`, `get_path`, and `get_bound_type`.
Cloning is handled through `clone_type_param_bound_impl`, allowing trait bounds to live behind polymorphic `TypeParamBound` pointers.

## Control Flow
This file is interface-heavy. Runtime flow primarily consists of creating bounds from parsed/lowered type paths, visiting them during traversal, and rendering them for diagnostics. Lifetime binders are stored explicitly and later walked before the `TypePath` child in the default visitor.

## Dependencies
The header depends on `rust-hir-bound-abstract.h` for `TypeParamBound`, `rust-hir-path.h` for `TypePath`, and `rust-hir-generic-param.h` for `LifetimeParam` and related generic metadata.

## Integration Points
`ImplTraitType` and `TraitObjectType` in `rust-hir-type.h` store vectors of `TypeParamBound`, so this class is one of the primary concrete bound implementations they hold.
`TypePath::to_trait_bound` and `ParenthesisedType::to_trait_bound` produce or forward to this type.
Where-clause and generic-parameter visitors traverse trait bounds through `HIRFullVisitor` and `HIRTypeVisitor`.

## Risks
The design assumes a trait bound can be faithfully represented by a `TypePath` plus auxiliary lifetime and polarity metadata; if later Rust features require richer syntax, this class may need expansion.
`get_mappings` returns by value rather than by reference, unlike many neighboring HIR nodes, which can be harmless but is an API inconsistency risk.

## Test/Build Signals
This header has no direct tests. Build signals come from successful compilation of type-bound containers and visitors.
Traversal in `DefaultHIRVisitor::walk(TraitBound&)` is a practical correctness check because it exercises both lifetime binders and the nested path.
