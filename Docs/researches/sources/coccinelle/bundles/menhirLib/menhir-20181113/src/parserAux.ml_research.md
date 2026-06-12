# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/parserAux.ml

## Purpose
`parserAux.ml` holds utilities shared by the two Menhir parsers. It defines early parse-time production structures and performs immediate normalization and validation around precedence, producer naming, and identifier sanity.

## Important APIs/data structures
The key parse-time types are `early_producer`, `early_producers`, `early_production`, and `early_productions`. Core functions are `new_precedence_level`, `new_production_level`, `new_on_error_reduce_level`, `check_production_group`, `normalize_producers`, `override`, `producer_names`, `validate_pointfree_action`, and `valid_ocaml_identifier`.

## Control flow
The module keeps monotonically increasing counters for precedence/production ordering. `check_production_group` compares defined identifiers across right-hand sides that share one semantic action and raises a structured error on mismatch. `normalize_producers` fills in conventional names `_1`, `_2`, and so on for unnamed producers. Validation helpers delegate lexical checks to `Lexpointfree`.

## Dependencies
It depends on `Stdcompat`, `Positions`, `Stretch`, `Syntax`, `InputFile`, `Error`, `Option.fold`, and `Lexpointfree`.

## Integration points
Both parser variants depend on this module for early AST normalization. `newRuleSyntax.ml` reuses `valid_ocaml_identifier`, and the parser frontends rely on the precedence/production ordering values later in conflict resolution.

## Risks
This file encodes early-phase assumptions about naming and shared-action groups. Counter ordering affects precedence and reduce/reduce tie-breaking later, so accidental resets or reordering would change parser behavior globally.

## Test/build signals
Strong signals include parser acceptance of unnamed producers, correct `%prec` conflict errors, valid point-free action parsing, and stable precedence behavior across multiple declarations.
