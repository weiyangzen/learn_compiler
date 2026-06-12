# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-expr.h

## Purpose
`rust-hir-type-check-expr.h` declares `TypeCheckExpr`, the main expression-type visitor for the GCC Rust HIR type checker. It is the public interface that turns any `HIR::Expr` into a `TyTy::BaseType` and defines the expression forms the implementation is expected to support.

## Important APIs/Data Structures
- `TypeCheckExpr::Resolve(HIR::Expr&)` is the canonical entry point for expression typing.
- `TypeCheckExpr::ResolveOpOverload(...)` exposes operator-overload resolution through lang items plus operand metadata.
- The class inherits `TypeCheckBase` and `HIR::HIRExpressionVisitor`, so it combines shared type-check utilities with visitor dispatch over HIR expression nodes.
- Core state is the `infered` result pointer, which stores the final `TyTy::BaseType*`.
- Helper hooks include `resolve_root_path`, `resolve_segments`, `resolve_operator_overload`, `resolve_fn_trait_call`, and `validate_arithmetic_type`.

## Control Flow
The expected control flow is visitor-driven: `Resolve` constructs a resolver, dispatches through `accept_vis`, and each `visit(...)` implementation is responsible for resolving child expressions, applying coercions/unification, and writing the final type into `infered`. Path expressions are split into root lookup plus segment resolution, while overloaded operators and `Fn` trait calls have dedicated helper paths.

## Dependencies
- HIR expression nodes from `rust-hir-expr.h`.
- Shared checker machinery from `rust-hir-type-check-base.h`.
- Visitor interfaces from `rust-hir-visitor.h`.
- TyTy type representations from `rust-tyty.h`.

## Integration Points
This header is the contract consumed by statement, item, pattern, struct-expression, and general type-check support code. Other units call `TypeCheckExpr::Resolve` whenever they need the type of an initializer, function body, path, pattern subexpression, or struct field value.

## Risks
- Several visitor methods are explicitly unimplemented or stubbed, including async forms, `ErrorPropagationExpr`, `RangeToInclExpr`, and `WhileLetLoopExpr`; callers must tolerate partial language coverage.
- Struct field visitor nodes are marked unreachable here and must instead be handled by `rust-hir-type-check-struct-field.h`; misuse will trip hard assertions.
- The class stores the result in mutable internal state, so every visitor path must set `infered` consistently to avoid propagating stale or null results.

## Test/Build Signals
This header has no standalone build logic or tests. Its signal is structural: the large visitor surface mirrors supported HIR expression kinds, and the TODO/stubbed visitors identify areas likely covered by failing or missing frontend tests elsewhere in the GCC Rust testsuite.
