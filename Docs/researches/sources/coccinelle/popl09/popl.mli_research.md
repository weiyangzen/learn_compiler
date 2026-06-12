# Research: sources/coccinelle/popl09/popl.mli

## Purpose
Declares the public POPL09 pipeline API for converting rules into top-level CTL formulas.

## Important APIs/Data Structures
Exports type aliases `cocci_predicate` and `formula`, plus `val popl : Ast_cocci.rule -> Asttoctl2.top_formula list`.

## Control Flow
No execution logic is in the interface. It defines the facade presented by the POPL09 subsystem.

## Dependencies
Depends on `Lib_engine`, `Ast_cocci`, `Ast_ctl`, `Wrapper_ctl`, and `Asttoctl2`.

## Integration Points
Used wherever the engine selects the POPL09 rule translation path.

## Risks
The signature looks broad but the implementation only supports a restricted subset of rules.

## Test/Build Signals
Compilation and end-to-end rule translation tests provide the useful signal.
