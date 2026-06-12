# Research: sources/coccinelle/popl/popl.ml

## Purpose
Provides the high-level POPL translation pipeline from a Coccinelle rule to one or more CTL formulas.

## Important APIs/Data Structures
Defines local aliases `cocci_predicate` and `formula`, then exports `popl : Ast_cocci.rule -> Asttoctl2.top_formula list`. Internal helper `poplz` handles a decomposed rule triple.

## Control Flow
`popl` accepts only `Ast_cocci.CocciRule` and ignores other rule kinds. `poplz` requires exactly one AST in the rule, then runs `Asttopopl.top`, `Insert_befaft.insert_befaft`, `Insert_quantifiers.insert_quantifiers`, and `Popltoctl.toctl` in sequence, returning a singleton list.

## Dependencies
Depends on `Ast_cocci`, `Ast_ctl`, `Wrapper_ctl`, `Asttoctl2`, and the local POPL translation passes.

## Integration Points
This is the orchestration layer that ties together the POPL submodules and exposes a single callable entry for other engine code.

## Risks
The pipeline only handles a restricted rule form: one rule, one AST, and only supported constructs in the translator. Unsupported cases fail hard rather than degrading gracefully.

## Test/Build Signals
A successful build confirms type compatibility across all pipeline stages. Behavioral signal is successful formula generation for the POPL-supported subset of semantic patches.
