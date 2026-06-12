# Research: sources/gcc/gcc/rust/ast/rust-path.h

## Purpose
`rust-path.h` declares the AST types for Rust paths, qualified paths, and generic arguments. It sits near the bottom of the Rust AST dependency graph because paths are reused by expressions, patterns, types, imports, attributes, and trait references.

## Important APIs/data structures
- `PathIdentSegment` is the smallest path component and recognizes special names like `super`, `crate`, `self`, and `Self`.
- `GenericArgsBinding`, `GenericArg`, `ConstGenericParam`, and `GenericArgs` model the generic argument surface, including the deliberate `GenericArg::Kind::Either` ambiguity for const-vs-type syntax.
- `PathExprSegment` and `Path` define expression/pattern-path syntax; `Path` itself inherits `Pattern`.
- `PathInExpression` extends `Path` with expression behavior and optional leading scope resolution.
- `TypePathSegment`, `TypePathSegmentGeneric`, `TypePathFunction`, `TypePathSegmentFunction`, and `TypePath` represent type-level path syntax, including associated generic args and `Fn(...) -> ...`-style segments.
- `QualifiedPathType`, `QualifiedPathInExpression`, and `QualifiedPathInType` model `<T as Trait>::Assoc`-style syntax in both expression and type positions.

## Control flow
- Construction is mostly by value plus `unique_ptr` ownership for nested `Type` or `Expr` members.
- Ambiguous generic arguments are preserved structurally instead of resolved during parsing; later passes can call `disambiguate_to_const()` or `disambiguate_to_type()`.
- `accept_vis()` on `GenericArg` branches internally by `Kind`: const arguments visit expressions, type arguments visit types, and ambiguous arguments intentionally visit nothing.
- Several helper methods convert richer paths into simpler forms, but they are conservative and return empty/error forms when segments do not meet the simple-path restrictions.
- Copy constructors and assignment operators deep-clone pointer members to keep AST ownership local and nonshared.

## Dependencies
- The header includes `optional.h`, `rust-ast.h`, node-id mapping support, and system headers.
- It depends on broad AST concepts from the base layer: `Pattern`, `Type`, `Expr`, `GenericParam`, `Lifetime`, `Identifier`, `TraitBound`, and `ASTVisitor`.
- `Analysis::Mappings` is used throughout for stable `NodeId` assignment.

## Integration points
- Parser code uses these declarations everywhere a Rust path can appear: imports, item names, generic args, pattern ranges, type references, associated items, and attributes.
- Name resolution and HIR lowering consume `NodeId`s, raw segment names, and conversion helpers like `convert_to_simple_path()` and `as_simple_path()`.
- Trait and bound parsing depend on `TypePath` and `QualifiedPath*` forms to preserve associated-type and fully qualified syntax.
- Macro and attribute code also reuse `SimplePath` and generic-argument rendering from this layer.

## Risks
- Like other AST headers in this area, several assignment operators clone into vectors or pointers without an explicit clear-first step for every owned container, which can hide accidental duplication under reassignment.
- `GenericArg` stores three partially overlapping representations (`expression`, `type`, `path`) keyed by `Kind`; misuse of getters outside their asserted branch will fail only at runtime in checked builds.
- `Path` inheriting from `Pattern` and `PathInExpression` inheriting from both `Path` and `ExprWithoutBlock` is semantically accurate for Rust, but it increases coupling between grammar categories.
- Error states are often represented by empty identifiers or null pointers, so invariants are distributed across helper methods rather than enforced by type system separation.

## Test/build signals
- The header is heavily reused, so compile breakage in many Rust frontend components is an immediate signal when these declarations drift.
- Important behavioral tests should cover ambiguous generic arguments, special path segments (`self`, `super`, `crate`, `Self`), qualified paths, and conversion to `SimplePath`.
- Visitor tests are also relevant because `GenericArg::accept_vis()` intentionally skips ambiguous forms until later semantic resolution.
