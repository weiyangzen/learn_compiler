# Research: sources/coccinelle/popl09/popltoctl.mli

## Purpose
Declares the conversion from `popl09` sequences to top-level CTL formulas.

## Important APIs/Data Structures
Exports aliases `cocci_predicate` and `formula`, plus `val toctl : Ast_popl.sequence -> Asttoctl2.top_formula`.

## Control Flow
No logic is contained in the interface. It fixes the output boundary for the `popl09` translation stage.

## Dependencies
Depends on `Lib_engine`, `Ast_cocci`, `Ast_ctl`, `Wrapper_ctl`, `Ast_popl`, and `Asttoctl2`.

## Integration Points
Used by `popl09/popl.ml` and available to any caller that already has a `popl09` sequence.

## Risks
The type alone does not reflect the complexity of the semantics encoded by the implementation.

## Test/Build Signals
Compilation and semantic translation tests are the relevant signals.
