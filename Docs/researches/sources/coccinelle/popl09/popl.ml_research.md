# Research: sources/coccinelle/popl09/popl.ml

## Purpose
Coordinates the POPL09 rule-to-CTL translation pipeline.

## Important APIs/Data Structures
Defines local `cocci_predicate` and `formula` aliases and exports `popl : Ast_cocci.rule -> Asttoctl2.top_formula list`. Helper `poplz` runs the translation for decomposed rule triples.

## Control Flow
`popl` accepts only `Ast_cocci.CocciRule` values in `Normal` mode. `poplz` requires exactly one AST payload, then runs `Asttopopl.top`, `Insert_quantifiers.insert_quantifiers`, and `Popltoctl.toctl`, returning a singleton list.

## Dependencies
Depends on `Ast_cocci`, `Ast_ctl`, `Wrapper_ctl`, `Asttoctl2`, and the local `popl09` modules.

## Integration Points
This file is the `popl09` facade exposed to the rest of the engine.

## Risks
The pipeline remains limited to one rule and one AST, and unsupported translator inputs still fail at runtime.

## Test/Build Signals
Successful end-to-end generation of a formula for supported `Normal` Coccinelle rules is the practical signal.
