# Research: sources/gcc/gcc/rust/ast/rust-ast-visitor.cc

## Purpose
`rust-ast-visitor.cc` is the default recursive traversal implementation for the Rust AST. It provides a complete read-only walk over the frontend tree and a small contextual extension that tracks whether traversal is currently inside a crate, inherent impl, trait impl, or trait.

## Important APIs/data structures
The file implements `DefaultASTVisitor` and `ContextualASTVisitor`. `DefaultASTVisitor` provides concrete `visit(...)` methods for the full AST surface plus helper routines such as `visit_function_params`, `visit_outer_attrs`, and `visit_inner_attrs` inherited from the header. The implementation covers tokens, paths, expressions, items, macros, patterns, statements, types, and builtin nodes like `FormatArgs` and `OffsetOf`. `ContextualASTVisitor` adds a `StackedContexts<Kind> ctx` discipline and overrides selected root/container visits.

## Control flow
`DefaultASTVisitor` is a conventional depth-first traversal. Methods usually visit outer attributes first, then node-specific children in source order, then inner attributes or bodies where relevant. Collection-like nodes iterate through child vectors; wrapper nodes forward to their contained subnode. Functions and impl items delegate some repeated logic to `visit_function_params` and shared helpers in the header. `ContextualASTVisitor` surrounds `DefaultASTVisitor` calls with `ctx.enter(...)` / `ctx.exit()` for crate, inherent impl, trait impl, and trait nodes, establishing lightweight nesting context for subclasses.

## Dependencies
Direct includes are `rust-ast-visitor.h`, `rust-ast-full-decls.h`, `rust-ast.h`, `rust-builtin-ast-nodes.h`, `rust-path.h`, `rust-token.h`, `rust-expr.h`, `rust-macro.h`, `rust-pattern.h`, `rust-stmt.h`, and `rust-type.h`. The implementation therefore depends on nearly every AST family while still separating interface declarations from full definitions.

## Integration points
This file is the backbone for all read-only AST consumers: dumpers, analyzers, validators, and transformation visitors that inherit from it. `PointerVisitor` explicitly builds on this implementation for rewrite-capable traversal. `ContextualASTVisitor` provides a ready-made context stack for passes that need to know the enclosing trait/impl/crate while walking nodes.

## Risks
The visitor surface is large and manually maintained, so AST evolution can leave traversal gaps if new nodes are not wired in. There is one clear unfinished area: `DefaultASTVisitor::visit(FormatArgs&)` is a `FIXME` no-op, so builtin-format-argument substructure is not traversed here. The `Kind` enum in `ContextualASTVisitor` includes `FUNCTION` and `MODULE`, but this file only pushes contexts for crate/trait/impl cases, which suggests context coverage is intentionally partial or unfinished.

## Test/build signals
This file is a strong integration point for compile-time AST compatibility because it instantiates traversal over almost every node type. The recursive implementations are straightforward and low on hidden state, which reduces debugging complexity. There are no explicit tests, so correctness depends on downstream visitor-based passes exercising the coverage.
