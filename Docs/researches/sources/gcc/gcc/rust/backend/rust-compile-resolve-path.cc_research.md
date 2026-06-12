# Research: sources/gcc/gcc/rust/backend/rust-compile-resolve-path.cc

## Purpose
Resolves Rust HIR path expressions into backend `tree` references. This is the main bridge from typed/name-resolved paths to constants, variables, functions, constructors, extern items, impl items, and trait-default fallbacks.

## Important APIs/Data Structures
- `ResolvePathRef::Compile(HIR::QualifiedPathInExpression&, Context*)` and the `PathInExpression` overload are the public entry points.
- `resolve_path_like`, `resolve`, and `resolve_with_node_id` form the layered lookup pipeline.
- `attempt_constructor_expression_lookup` handles unit structs and data-less enum variants by synthesizing constructor expressions.
- `HIRCompileBase::query_compile(...)` is defined here as the final fallback into item/impl-item/trait-item compilation.
- Core inputs are `Analysis::NodeMapping`, `Resolver2_0::ImmutableNameResolutionContext`, `TyTy::BaseType`, and HIR lookup APIs from `Context`.

## Control Flow
- Lang items bypass normal segment lookup and resolve using the mapped lang-item node id.
- Normal resolution first fetches the expression type, then attempts name resolution from the immutable resolver context. Missing names fall back to constructor lookup.
- `resolve_with_node_id` checks in order for const declarations, closure bindings, local variables, pattern bindings, function declarations, intrinsic functions, const values, and unit/enum constructors.
- If those direct cases fail, `query_compile` asks the HIR mapping system whether the target is an item, extern item, impl item, or trait item and compiles the referenced definition on demand.
- Trait-item resolution includes probing for matching impl candidates; if none exist it falls back to an optional default trait method/body when available.

## Dependencies
- Uses `rust-compile-item.h`, `rust-compile-implitem.h`, `rust-compile-extern.h`, `rust-compile-expr.h`, and `rust-compile-intrinsic.h` for fallback compilation.
- Depends on trait probing and name resolution infrastructure from `rust-hir-trait-resolve.h`, `rust-hir-path-probe.h`, and `rust-hir-map.h`.
- Uses `TyTyResolveCompile` for constructor target types and `fold_expr` for constant discriminants.
- Relies on `Context` caches for vars, consts, closures, functions, and pattern bindings.

## Integration Points
- Expression lowering calls this file whenever a path is used as a value expression.
- Pattern range bounds in `rust-compile-pattern.cc` reuse it to lower path-based constants.
- Successful pattern-binding insertion is visible here through `lookup_pattern_binding`, which lets ordinary path expressions read names bound by a `match` pattern.
- Trait object and method-address code in `HIRCompileBase` depends on the same item/type lookup machinery.

## Risks
- Resolution order is behaviorally significant; moving checks can change whether a path selects a const, binding, function pointer, or on-demand compiled item.
- Constructor fallback assumes the enum layout and discriminant generation emitted by `rust-compile-type.cc`.
- Trait item fallback is subtle: missing impl candidates default to optional trait definitions, which can mask resolution bugs if probes are wrong.
- Several failure paths return `error_mark_node` silently after partial lookup, so downstream code must preserve and check error trees carefully.

## Test/Build Signals
- Good coverage points are local vars, const items, closures, enum unit variants, intrinsic functions, extern items, trait defaults, and impl method paths.
- Failures typically surface as unresolved value expressions, wrong function addresses, or incorrect constructor trees.
- The file’s mixed use of `rust_assert` and recoverable `error_mark_node` means both fatal and diagnostic-style regressions are possible.
