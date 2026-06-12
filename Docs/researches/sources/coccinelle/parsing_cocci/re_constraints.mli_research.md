# Research: sources/coccinelle/parsing_cocci/re_constraints.mli

## Purpose
`re_constraints.mli` declares the public pass that rewrites rule-level script constraints into more local rule-element constraints when possible.

## Important APIs/data structures
- `re_constraints : Ast_cocci.rule list -> Ast_cocci.rule list`

## Control flow
- The signature shows a pure-in-shape transformation from a rule list to a rewritten rule list, even though the implementation also mutates shared tables.

## Dependencies
- Depends on the semantic AST type `Ast_cocci.rule`.

## Integration points
- This pass is designed to slot into the late semantic-processing pipeline after rules have been converted to `Ast_cocci`.

## Risks
- The interface hides the implementation’s reliance on shared mutable state, so callers may assume the function is side-effect free when it is not.

## Test/build signals
- Build validation is straightforward via typechecking; semantic validation needs end-to-end tests that inspect resulting constraint placement.
