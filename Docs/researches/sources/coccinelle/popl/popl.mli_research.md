# Research: sources/coccinelle/popl/popl.mli

## Purpose
Declares the external POPL pipeline API from Coccinelle rules to CTL formulas.

## Important APIs/Data Structures
Exports local aliases `cocci_predicate` and `formula`, plus `val popl : Ast_cocci.rule -> Asttoctl2.top_formula list`.

## Control Flow
The interface itself has no flow. It defines the contract consumed by code that wants formulas without depending on the intermediate POPL stages.

## Dependencies
References `Lib_engine`, `Ast_cocci`, `Ast_ctl`, `Wrapper_ctl`, and `Asttoctl2` in the exposed types.

## Integration Points
Acts as the boundary module for the whole POPL prototype subsystem.

## Risks
The signature suggests a general rule-to-formulas conversion API, while the implementation supports only a narrow subset and may return `[]` for non-`CocciRule` inputs.

## Test/Build Signals
Compilation and end-to-end POPL translation tests are the relevant signals.
