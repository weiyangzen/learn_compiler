# Research: sources/coccinelle/popl09/ast_popl.ml

## Purpose
Defines the richer intermediate AST used by the `popl09` pipeline, extending the older POPL representation with explicit terms for `if` structure and dots-adjacent brace context.

## Important APIs/Data Structures
Core types are `sequence`, `term`, `element`, `dots`, and `dots_bef_aft`. New constructs include `IfThen`, `TExists`, and `AddingBetweenDots`/`DroppingBetweenDots`.

## Control Flow
This file is declarative only. The recursive structure is later traversed by translation, quantifier insertion, printing, and CTL conversion passes.

## Dependencies
Uses `Ast_cocci.rule_elem`, `Ast_cocci.meta_name`, and `Ast_cocci.end_info`.

## Integration Points
Shared by `asttopopl`, `insert_quantifiers`, `pretty_print_popl`, and `popltoctl` in the `popl09` directory.

## Risks
The added expressiveness increases the number of invariants that later passes must preserve, especially around `IfThen` and dots-between-braces annotations.

## Test/Build Signals
Compilation against all downstream pattern matches is the immediate signal. Any constructor churn will quickly surface in those modules.
