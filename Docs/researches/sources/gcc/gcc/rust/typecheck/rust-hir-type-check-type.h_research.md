# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-type.h

## Purpose
`rust-hir-type-check-type.h` declares the type-syntax-to-TyTy translation layer and the helper visitors used to resolve generic parameters and where-clause constraints.

## Important APIs/Data Structures
- `TypeCheckType::Resolve(HIR::Type&)` is the primary public API.
- `TypeCheckResolveGenericArguments::resolve(HIR::TypePathSegment&)` extracts explicit generic arguments from a type path segment.
- `TypeResolveGenericParam::Resolve(...)` and `ApplyAnyTraitBounds(...)` handle generic parameter typing and bound installation.
- `ResolveWhereClauseItem::Resolve(...)` records where-clause effects into `TyTy::RegionConstraints`.
- Private `TypeCheckType` helpers cover root-path resolution, segment probing, and associated-type lookup inside block contexts.

## Control Flow
The header reveals three layers:
1. syntax translation for concrete HIR types;
2. generic-parameter resolution before or during item typing;
3. where-clause processing that augments already created TyTy nodes with bounds and region constraints.
It also shows that type-path resolution is not a single lookup but a root-plus-segments pipeline with special handling for associated types.

## Dependencies
- `TypeCheckBase` for shared context, substitution, and predicate helpers.
- `HIR::HIRTypeVisitor` for concrete type syntax dispatch.
- TyTy region and predicate types through included base headers.

## Integration Points
The declared APIs are consumed by item, impl-item, extern-item, statement, trait-item, and expression type checking. In practice, this header defines the public surface for nearly all declared-type handling in the frontend.

## Risks
- The interface surface is broad and mixes translation, bound resolution, and where-clause handling, so changes here can have nonlocal effects across the type checker.
- Associated-type resolution depends on mutable block-context state, which is not obvious from callers that only see `Resolve(HIR::Type&)`.
- `TypeCheckResolveGenericArguments` is marked FIXME, signaling that part of the abstraction may be transitional or redundant.

## Test/Build Signals
The presence of dedicated helpers for generic params and where clauses is a good signal that these areas are exercised independently from ordinary type-path translation. The explicit FIXME on generic-argument extraction suggests maintainers already consider this surface somewhat unstable.
