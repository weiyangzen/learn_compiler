# Research: sources/gcc/gcc/rust/backend/rust-compile-resolve-path.h

## Purpose
Declares the backend helper that resolves typed HIR paths into GCC trees, covering both plain and qualified expression paths.

## Important APIs/Data Structures
- `ResolvePathRef::Compile(HIR::QualifiedPathInExpression&, Context*)`
- `ResolvePathRef::Compile(HIR::PathInExpression&, Context*)`
- `template <typename T> tree resolve_path_like(T &expr)` unifies the two path shapes.
- `resolve_with_node_id(...)` separates “node already known” resolution from the resolver lookup performed by `resolve(...)`.
- `attempt_constructor_expression_lookup(...)` is the private constructor fallback for ADTs.

## Control Flow
- Public entry points create a short-lived resolver object and immediately dispatch into `resolve_path_like`.
- The class structure makes path lowering layered: generic path normalization, resolver lookup, then final backend object selection.
- Constructor lookup is private, which signals that callers should not bypass the main resolution ordering.

## Dependencies
- Depends on `rust-compile-base.h` for `HIRCompileBase`, `Context`, and GCC tree support.
- The signatures rely on HIR path segment and node-mapping types from the broader Rust frontend/backend headers.

## Integration Points
- Used by expression lowering and pattern range-bound lowering.
- Exposes `resolve_with_node_id` for cases where another subsystem has already done name resolution and only backend object selection remains.

## Risks
- The template-based generic path entry point hides substantial behavior in the `.cc`; changes to HIR path APIs can silently ripple here.
- The header does not document resolution precedence, so maintainers must inspect the implementation before changing lookup order.

## Test/Build Signals
- Because the class is narrow and declaration-only, most regressions show up as implementation or linkage breakage rather than isolated header logic bugs.
- Signature drift against HIR path classes is the main compile-time risk.
