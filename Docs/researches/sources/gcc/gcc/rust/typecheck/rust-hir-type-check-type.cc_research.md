# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-type.cc

## Purpose
`rust-hir-type-check-type.cc` implements translation from Rust HIR type syntax into TyTy types. It covers function pointers, tuples, paths, qualified paths, arrays, slices, references, raw pointers, inferred types, never, trait objects, parenthesized types, impl traits, generic parameters, and where-clause items.

## Important APIs/Data Structures
- `TypeCheckType::Resolve(HIR::Type&)` is the central cached entry point.
- `TypeCheckResolveGenericArguments` extracts `HIR::GenericArgs` from a generic type path segment.
- `TypeResolveGenericParam` resolves `HIR::GenericParam` into `TyTy::ParamType` and applies trait bounds, including implicit `Sized`.
- `ResolveWhereClauseItem` records region constraints and bound inheritance from where clauses.
- The implementation uses `TyTy::FnPtr`, `TupleType`, `ReferenceType`, `PointerType`, `ArrayType`, `SliceType`, `DynamicObjectType`, `OpaqueType`, `InferType`, `ParamType`, and bound/predicate machinery.

## Control Flow
`Resolve` first checks `TypeCheckContext`, then visitor-dispatches and inserts the translated type into context.

Path handling is the most complex branch:
- `resolve_root_path` walks initial segments via lang-item or name-resolution lookup, skips crate/module prefixes, applies explicit or inferred substitutions, and stops early for enum roots.
- `resolve_segments` probes impls and bounds against the previous segment type, has a special `Big Self` path for resolving associated types in trait/impl block context, rejects enum variants in type position (`E0573`), and applies generic arguments or lifetime substitutions segment by segment.
- qualified paths resolve the receiver type, build/validate trait predicates, find associated items, optionally bind concrete impl items and substitutions, and continue through trailing segments.

Non-path cases are more direct:
- bare function types resolve late-bound lifetimes, parameter types, return type, and ABI/unsafety into `TyTy::FnPtr`;
- arrays resolve element type plus compile-time capacity expression, requiring `usize`-compatible capacity and building const TyTy wrappers from compiled constant expressions;
- references require a resolvable lifetime and build `TyTy::ReferenceType`;
- trait objects and impl traits collect object-safe trait-bound predicates into dynamic/opaque TyTy forms;
- inferred `_` types become general infer vars;
- generic parameter and where-clause helpers resolve and inherit trait/lifetime bounds, including anti-bounds and region constraints.

## Dependencies
- Trait resolution/probing from `rust-hir-trait-resolve.h`, `rust-hir-path-probe.h`, and `rust-hir-type-bounds.h`.
- Expression typing for array lengths from `rust-hir-type-check-expr.h`.
- Substitution support from `rust-substitution-mapper.h`.
- Utility/context helpers from `rust-type-util.h` and `rust-hir-type-check.h`.
- Constant compilation support from `rust-compile-base.h` and GCC `tree` infrastructure.

## Integration Points
Every other type-checking layer depends on this file for declared types, return types, field types, parameter types, path segments, trait-object bounds, and generic parameter setup. Its generic/where-clause helpers are also reused by item, trait-item, extern-item, and impl-item resolution.

## Risks
- Type-path resolution is tightly coupled to name resolution, impl probing, and substitution logic; this is one of the highest-complexity units in the subset.
- Associated type resolution inside `Self::Assoc` depends on block context and can silently fail if the correct trait/impl context is not pushed.
- Array capacity typing mixes TyTy unification with GCC constant compilation, making frontend behavior sensitive to both semantic and lowering pipelines.
- `ConstGenericParam` handling is still TODO, so generic const parameter support is incomplete at the parameter-resolution layer.

## Test/Build Signals
The file emits compatibility-focused diagnostics like `E0576`, `E0573`, and lifetime-resolution errors, and it contains explicit semantic commentary around `dyn` bounds, `?Sized`, and path probing. The presence of compiler-constant querying for array lengths is a strong build signal that successful type resolution here is prerequisite for later code generation, not just for diagnostics.
