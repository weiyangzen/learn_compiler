# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-expr.cc

## Purpose
This file lowers Rust AST expressions into HIR expressions. It handles ordinary expression nodes, delegates block-shaped forms to block-specific lowerers, and performs some semantic shaping for closures, ranges, inline assembly, builtin nodes, and control-flow termination.

## Important APIs/Data Structures
`ASTLoweringExpr::translate` is the main entry point. The file implements visitors for tuple/index expressions, blocks, paths, calls, assignments, arrays, literals, arithmetic/comparison/boolean operations, struct expressions, control-flow expressions, borrowing and dereference, closure expressions, `InlineAsm`, `LlvmInlineAsm`, `FormatArgs`, and `OffsetOf`. It also defines helper functions that map `AST::InlineAsmOperand` variants into `HIR::InlineAsmOperand` values.

## Control Flow
Lowering is almost entirely recursive: each visitor lowers child expressions or types first, allocates a fresh `NodeMapping`, then constructs the corresponding HIR node. Block-like expressions are delegated to `ASTLoweringBlock`, `ASTLoweringIfBlock`, `ASTLoweringIfLetBlock`, or `ASTLoweringExprWithBlock`. Return expressions mark the `terminated` flag. Some nodes are special-cased: identifier expressions are rebuilt as one-segment `HIR::PathInExpression`, double borrows and double references synthesize extra wrapping HIR nodes, and `ConstBlock`/inline-asm const operands assert that nested expressions lower to `HIR::AnonConst`.

## Dependencies
This file depends on the shared lowering base, block and pattern/type/struct-field lowerers, builtin AST node declarations, diagnostics, HIR mapping support, and HIR expression type definitions.

## Integration Points
Expression lowering is used from item, statement, pattern-bound, impl-item, trait-item, and extern-item lowering. The resulting HIR expressions are inserted into `Analysis::Mappings`, so name resolution, type checking, and later code generation all depend on its output shape.

## Risks
Unsupported features deliberately stop at diagnostics: `box` expressions call `rust_sorry_at`, `FormatArgs` lowering is not implemented, and only a narrow subset of `llvm_asm` is accepted. The call-expression lowering uses `UNKNOWN_NODEID` for one mapping, which is a potential bookkeeping compromise. Several code paths rely on assertions about prior desugaring or expected expression kinds, so upstream AST changes could fail hard.

## Test/Build Signals
Expression-heavy compile tests are the main signal. In particular, tests for function/method calls, borrow and deref chains, struct update syntax, closure parameters, return termination, inline assembly support limits, `offset_of!` lowering, and unsupported `format_args!`/`box` behavior are relevant.
