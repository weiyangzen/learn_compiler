# Research: sources/coccinelle/engine/asttoctl.mli

## Purpose
A legacy or simplified interface for translating `Ast_cocci.rule` values into CTL formulas. It exposes the older `formula list` API that operates on string-based modifiers rather than the richer `top_formula` form used by `asttoctl2`.

## Important APIs/Data Structures
- The exported surface is `type cocci_predicate`, `type formula`, and `val asttoctl : Ast_cocci.rule -> string list list -> formula list`.
- Visible OCaml definitions and type/module names include `cocci_predicate`, `formula`, `asttoctl`.

## Control Flow
As an interface file, it has no executable control flow. The important contract is the `asttoctl` signature and the `cocci_predicate`/`formula` type aliases.

## Dependencies
- Dependencies are implicit and come from the surrounding Coccinelle tree rather than from local imports or includes.

## Integration Points
The file integrates with Coccinelle's core OCaml engine, either as a public interface, an internal translator/checker, or a build hook for that library.

## Risks
Engine modules rely on shared AST invariants, global flags, and cross-module assumptions; subtle upstream AST or control-flow changes can break correctness without obvious local errors.

## Test/Build Signals
Build confidence comes from successful OCaml compilation into the engine library and from broader `spatch` regression suites that exercise the exported translators and checkers transitively.
