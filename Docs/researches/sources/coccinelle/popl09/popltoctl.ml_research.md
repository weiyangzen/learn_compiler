# Research: sources/coccinelle/popl09/popltoctl.ml

## Purpose
Translates the richer `popl09` intermediate AST into CTL formulas, including explicit handling for `if` structure and between-dots brace state.

## Important APIs/Data Structures
Exports `toctl` and defines many helper combinators: `contains_modif`, `ctl_exists`, `predmaker`, `ctl_seq`, `ctl_term`, `guard_ctl_term`, `ifthen`, and `do_between_dots`. It also uses `Flag_popl.mark_all` and `Flag_popl.keep_all_wits` to control witness behavior.

## Control Flow
The translator recursively descends the `Ast_popl` tree. Atomic terms become `Match` predicates with continuation structure, `IfThen` expands into a control-flow formula using branch predicates and optional after-code matching, dots become `AU` formulas over guarded nested sequences, and `AddingBetweenDots`/`DroppingBetweenDots` become `CTL.Let` expressions keyed by synthetic refs.

## Dependencies
Depends on `Ast_popl`, `Ast_cocci`, `Visitor_ast`, `Ast_ctl`, `Lib_engine`, `Asttoctl2`, and `Flag_popl`.

## Integration Points
Consumes output from `asttopopl` and `insert_quantifiers`, and emits `Asttoctl2.CODE` formulas for the broader engine.

## Risks
This module encodes subtle semantics, especially around witness retention, modifications, branch control flow, and brace context references. It also relies on specific AST constructor shapes from older Coccinelle internals.

## Test/Build Signals
Compilation validates structural compatibility, but semantic regression tests over branches, modifications, and dots-adjacent braces are needed for confidence.
