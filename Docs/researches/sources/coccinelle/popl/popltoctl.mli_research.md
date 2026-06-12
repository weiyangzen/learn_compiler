# Research: sources/coccinelle/popl/popltoctl.mli

## Purpose
Declares the POPL-to-CTL conversion boundary.

## Important APIs/Data Structures
Exports aliases `cocci_predicate` and `formula`, plus `val toctl : Ast_popl.sequence -> Asttoctl2.top_formula`.

## Control Flow
No executable logic in the interface. It states that a normalized POPL sequence is reduced to one top-level CTL formula.

## Dependencies
Depends on `Lib_engine`, `Ast_cocci`, `Ast_ctl`, `Wrapper_ctl`, `Ast_popl`, and `Asttoctl2`.

## Integration Points
Used by `popl.ml` and any caller that wants direct access to the final translation stage.

## Risks
The simple type hides a complex set of semantic assumptions about dots, witnesses, and supported rule constructs.

## Test/Build Signals
Compilation ensures contract stability. Semantic tests on representative POPL ASTs provide the real signal.
