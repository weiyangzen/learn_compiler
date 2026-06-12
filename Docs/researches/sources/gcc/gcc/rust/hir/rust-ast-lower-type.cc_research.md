# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-type.cc

## Purpose
Implements the Rust frontend's AST-to-HIR lowering for type-oriented syntax. The file covers plain type paths, qualified paths, general type forms, generic parameters, type/lifetime bounds, and where-clause items. It is the main bridge from parser AST nodes in `AST::*` to ownership-aware HIR nodes in `HIR::*` for the type system.

## Important APIs/Data Structures
- `ASTLowerTypePath::translate(AST::TypePath&)`: visitor entry point that lowers segmented type paths into `HIR::TypePath`.
- `ASTLowerQualifiedPathInType::translate(AST::QualifiedPathInType&)`: lowers `<T as Trait>::Assoc`-style type syntax into `HIR::QualifiedPathInType`.
- `ASTLoweringType::translate(AST::Type&, bool, bool)`: central dispatcher for all type forms; inserts the finished HIR node into `Analysis::Mappings`.
- `ASTLowerGenericParam::translate(AST::GenericParam&)`: lowers lifetime, const, and type generic parameters into `HIR::GenericParam`.
- `ASTLoweringTypeBounds::translate(AST::TypeParamBound&)`: converts trait and lifetime bounds into `HIR::TypeParamBound`.
- `ASTLowerWhereClauseItem::translate(AST::WhereClauseItem&)`: lowers where-clause items into `HIR::WhereClauseItem`.
- `Analysis::NodeMapping`: attached to almost every created HIR node using current crate id, AST node id, fresh HIR id, and sometimes a fresh local def id.
- HIR containers are built with `std::unique_ptr` vectors, so ownership transfers happen immediately during lowering.

## Control Flow
- Each `translate` method constructs a lowering visitor, dispatches through `accept_vis`, asserts a non-null result, and returns the raw pointer to the caller.
- Type path lowering walks each AST segment, stores the current lowered segment in `translated_segment`, then packages the collected segments into a `HIR::TypePath`.
- Qualified type path lowering first lowers the qualifier type, optionally lowers the `as` trait path, then lowers the associated segment and trailing segments before constructing `HIR::QualifiedPathInType`.
- `ASTLoweringType::visit(...)` methods are per-type constructors:
  - structural recursion for tuple, array, reference, pointer, slice, parenthesized, function, trait-object, and impl-trait forms;
  - direct delegation for `AST::TypePath` and `AST::QualifiedPathInType`;
  - leaf-node construction for inferred and never types.
- After a type is lowered, `ASTLoweringType::translate` records the node in `mappings.insert_hir_type(...)` and stores the source location keyed by HIR id.
- Generic parameter lowering branches by parameter kind:
  - lifetime params build an embedded `HIR::Lifetime`;
  - const params lower both their declared type and optional default expression;
  - type params lower bounds and optional default types.
- Bound lowering distinguishes `AST::TraitBound` from `AST::Lifetime`, computes `BoundPolarity`, and clones for-lifetime binders into HIR lifetime params.
- Where-clause lowering builds either lifetime constraints or type-bound constraints, recursively lowering nested lifetimes, types, and bounds.

## Dependencies
- Includes local lowering infrastructure from `rust-ast-lower-base.h` and expression lowering through `rust-ast-lower-expr.h`.
- Uses HIR path/type declarations from `rust-hir-path.h` and related headers.
- Depends heavily on global `Analysis::Mappings` state for id allocation and node registration.
- Reuses helper methods inherited from `ASTLoweringBase`, such as `lower_generic_args`, `lower_lifetime`, `lower_bound`, `lower_qualifiers`, and `lower_loop_label`-style utilities defined elsewhere.
- Uses frontend diagnostics helpers like `rust_assert`, `rust_error_at`, `rust_unreachable`, and `rich_location`.

## Integration Points
- Called by item, expression, and block lowering whenever type syntax appears in signatures, casts, references, arrays, generic declarations, and where clauses.
- Feeds later compiler stages by ensuring every HIR type carries a stable `NodeMapping` and source `location_t`.
- Shares generic/bound output types with the HIR tree classes declared under `hir/tree/`, especially `TypeParamBound`, `Lifetime`, and path/type nodes.
- `impl Trait` policy is parameterized by callers through `impl_trait_allowed`, so higher-level lowering code controls context-sensitive legality.

## Risks
- `translated_segment` and `translated` are raw pointers managed by convention; misuse in future edits could leak or double-wrap nodes.
- Several comments mark incomplete behavior:
  - generic binding args in `visit(AST::TypePathSegmentGeneric&)` are still `TODO`;
  - where-clause location insertion is commented out;
  - `TypeBoundWhereClauseItem` contains a `FIXME` around for-lifetimes handling.
- `emit_impl_trait_error` reports the error but still constructs an `HIR::ImplTraitType`, so downstream code must tolerate erroneous HIR.
- Bound lowering copies `HIR::LifetimeParam` out of `HIR::GenericParam*` with `static_cast`, which assumes the AST variant guarantees the concrete type.

## Test/Build Signals
- The file contains many `rust_assert`/`rust_unreachable` guards, indicating invariants are expected to be enforced during lowering and in debug builds.
- Location and HIR-id registration in `Analysis::Mappings` are explicit postconditions for successful lowering.
- Diagnostic signal for invalid context is `ErrorCode::E0562` for `impl Trait` outside allowed return positions.
- The presence of `TODO`/`FIXME` notes suggests good regression coverage should include generic segment arguments, where clauses, and error recovery paths, not only happy-path type lowering.
