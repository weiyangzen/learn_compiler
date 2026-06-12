# Research: sources/coccinelle/parsing_cocci/function_prototypes.mli

## Purpose
This interface exposes the function-prototype synthesis pass that can augment a parsed rule with an extra prototype-oriented rule derived from function definitions.

## Important APIs/Data Structures
- `process` takes:
  the original rule name,
  its metavariable declarations,
  dropped isomorphism names,
  minus and plus `Ast0` rules,
  and the rule type.
- It returns:
  an updated `(metavars * minus_rule)` pair for the original rule,
  plus an optional generated `Ast_cocci.rule_with_metavars`.

## Control Flow
- The optional return makes clear that prototype synthesis is conditional.
- The updated first component shows that even when no extra rule is emitted, the original minus rule may still be rewritten to reinsert adjusted function definitions or extra metavariables.

## Dependencies
- Interface-level dependencies are `Ast0_cocci` and `Ast_cocci`.
- The signature reveals cross-representation work: inputs are `Ast0`, while the optional generated rule is already converted to `Ast_cocci`.

## Integration Points
- Intended for a parsing pipeline stage that still has minus/plus `Ast0` trees available but is beginning to construct final `Ast_cocci` rules.

## Risks
- The mixed-representation return type makes ordering constraints important: callers must know when `Ast0` and `Ast` forms are expected.
- The interface does not reveal the heuristic nature of function matching or parameter generalization.

## Test/Build Signals
- Compile-time checks catch signature drift.
- Integration tests should assert both branches of the optional result and inspect the generated prototype rule dependencies.
