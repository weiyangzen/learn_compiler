# Research: sources/coccinelle/engine/c_vs_c.mli

## Purpose
The compact interface for C-to-C comparison helpers. It exposes just the type-equality, type-merge, and subexpression-search operations needed by the rest of the engine.

## Important APIs/Data Structures
- It exports `eq_type`, `merge_type`, and `subexpression_of_expression` over `Ast_c.fullType` and `Ast_c.expression` values.
- Visible OCaml definitions and type/module names include `eq_type`, `merge_type`, `subexpression_of_expression`.

## Control Flow
The file is declarative only; the exposed function signatures define the module contract.

## Dependencies
- Dependencies are implicit and come from the surrounding Coccinelle tree rather than from local imports or includes.

## Integration Points
The file integrates with Coccinelle's core OCaml engine, either as a public interface, an internal translator/checker, or a build hook for that library.

## Risks
Engine modules rely on shared AST invariants, global flags, and cross-module assumptions; subtle upstream AST or control-flow changes can break correctness without obvious local errors.

## Test/Build Signals
Build confidence comes from successful OCaml compilation into the engine library and from broader `spatch` regression suites that exercise the exported translators and checkers transitively.
