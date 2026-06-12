# Research: sources/coccinelle/parsing_cocci/unitary_ast0.mli

## Purpose
`unitary_ast0.mli` exposes the rule-list pass that computes and applies unitary metavariable annotations on parsed AST0 rules.

## Important APIs/data structures
- `val do_unitary : Ast0_cocci.parsed_rule list -> Ast0_cocci.parsed_rule list`
- The commented-out older signature shows the module previously worked over separate minus/plus/iso tuples; the current API hides that internal structure behind `parsed_rule`.

## Control flow
- The interface indicates batch processing over a list of parsed rules, which matches the implementation's cross-rule dependency analysis.

## Dependencies
- Depends on `Ast0_cocci.parsed_rule`.

## Integration points
- Intended to run after the parser has assembled complete parsed rules and before semantic matching uses purity flags.

## Risks
- Because the pass is whole-list rather than per-rule, callers must preserve rule order.

## Test/build signals
- Interface stability around `parsed_rule` is the main build signal.
- Runtime correctness is validated through later matching behavior rather than local tests.
