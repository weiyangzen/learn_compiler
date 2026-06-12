# Research: sources/coccinelle/engine/check_exhaustive_pattern.ml

## Purpose
A maintenance guard module that enumerates AST constructor shapes so developers notice when `Ast_cocci` or related ASTs evolve. Its job is less about runtime transformation and more about forcing updates to matching/transformation code when the AST changes.

## Important APIs/Data Structures
- The important structures are the `dumb_astcocci_rule_elem`, `dumb_astcocci_decl`, `dumb_astcocci_initialiser`, `dumb_astcocci_field`, `dumb_astcocci_ann_field`, `dumb_astcocci_expr`, `dumb_astcocci_fulltype`, and `dumb_astcocci_type` functions.
- Visible OCaml definitions and type/module names include `dumb_astcocci_rule_elem`, `dumb_astcocci_decl`, `dumb_astcocci_initialiser`, `dumb_astcocci_field`, `dumb_astcocci_ann_field`, `dumb_astcocci_expr`, `dumb_astcocci_fulltype`, `dumb_astcocci_type`, `A`, `B`, `F`.

## Control Flow
The file defines a family of `dumb_astcocci_*` functions that pattern-match over rule elements, declarations, initializers, fields, expressions, and types. The module does almost no computation beyond exhaustively listing constructors, so compiler warnings or impossible-case failures become the real feedback mechanism.

## Dependencies
- It depends directly on `Ast_cocci`, `Ast_c`, and `Control_flow_c`, and it is conceptually tied to downstream modules like `pattern.ml` and `transformation.ml` noted in comments.

## Integration Points
The file integrates with Coccinelle's core OCaml engine, either as a public interface, an internal translator/checker, or a build hook for that library.

## Risks
Engine modules rely on shared AST invariants, global flags, and cross-module assumptions; subtle upstream AST or control-flow changes can break correctness without obvious local errors.

## Test/Build Signals
Build confidence comes from successful OCaml compilation into the engine library and from broader `spatch` regression suites that exercise the exported translators and checkers transitively.
