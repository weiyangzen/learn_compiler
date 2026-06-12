# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-path.h

## Purpose
This header defines the HIR path model used by the GCC Rust frontend for expression paths, type paths, qualified paths, and the generic-argument payloads attached to those paths. It also bridges paths into other HIR domains by making expression paths usable as patterns and type paths convertible into trait bounds.

## Important APIs/Data Structures
`PathIdentSegment` stores the textual path segment token and exposes `create_error`, `is_error`, and `to_string`.
`GenericArgsBinding`, `ConstGenericArg`, and `GenericArgs` model type, const, binding, and lifetime generic arguments with deep-copy support for owned `Type` and `Expr` nodes.
`PathExprSegment` combines a `PathIdentSegment`, `GenericArgs`, `Analysis::NodeMapping`, and `location_t` for expression/pattern paths.
`PathPattern` is the shared base for path-shaped patterns, with segmented and lang-item modes plus `convert_to_simple_path`.
`PathInExpression` is both a `PathPattern` and a `PathExpr`, making one node usable by expression visitors and pattern visitors.
`TypePathSegment`, `TypePathSegmentGeneric`, `TypePathFunction`, and `TypePathSegmentFunction` model plain, generic, and function-style type path segments.
`TypePath` is a `TypeNoBounds` subtype for type references and exposes `as_simple_path`, `to_trait_bound`, and visitor entry points.
`QualifiedPathType`, `QualifiedPathInExpression`, and `QualifiedPathInType` model `<T as Trait>::Assoc` style paths for disambiguation.

## Control Flow
This file is mostly declarative. Runtime flow is centered on cloning, stringification, and visitor dispatch. Constructors capture ownership of child nodes, copy constructors and assignment operators deep-clone polymorphic children, and `accept_vis` hooks route traversal into `HIRFullVisitor`, `HIRExpressionVisitor`, `HIRPatternVisitor`, or `HIRTypeVisitor`. Conversion helpers like `as_simple_path`, `convert_to_simple_path`, and `to_trait_bound` act as semantic adapters between path forms.

## Dependencies
The header depends directly on `rust-hir-map.h` for `NodeMapping`, `rust-hir-simple-path.h` for simple-path conversion targets, `rust-hir-type-no-bounds.h` for type inheritance, `rust-hir-pattern-abstract.h` for `PathPattern`, and `rust-hir-expr-abstract.h` for `PathExpr`. It also relies on shared frontend types such as `Identifier`, `Lifetime`, `LangItem::Kind`, `AST::Attribute`, `location_t`, and `tl::optional`.

## Integration Points
Expression lowering, name resolution, pattern matching, and type analysis all converge here because paths can carry generic arguments, lang-item references, and qualified associated-item lookups.
`TypePath::to_trait_bound` lets later type/bound code reinterpret suitable path types as trait bounds.
`as_simple_path` and `convert_to_simple_path` provide a downgrade path to AST/simple-path consumers when no generic or function syntax blocks it.
The visitor interfaces declared elsewhere rely on the exact node split in this file to traverse path internals correctly.

## Risks
This file contains several error-state constructors that encode invalid nodes as empty strings or empty segment vectors, so callers must consistently check `is_error`.
Multiple classes own polymorphic children through `unique_ptr`; copy/assignment correctness depends on every clone path staying complete.
The class graph is dense: `PathInExpression` and `QualifiedPathInExpression` participate in both expression and pattern hierarchies, which raises the chance of missing a visitor overload or mishandling one mode.
Lang-item and segmented modes share APIs in some classes but not others, so assertions guard against invalid access patterns.

## Test/Build Signals
There are no local tests in this header. Build confidence comes from successful compilation of visitor implementations and all call sites that instantiate or clone these nodes.
The presence of explicit copy constructors and `clone_*` APIs is a signal that ownership semantics are important and regressions here are likely to surface as compile-time errors or traversal crashes rather than silent ABI changes.
