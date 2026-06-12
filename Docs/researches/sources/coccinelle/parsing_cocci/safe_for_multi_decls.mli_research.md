# Research: sources/coccinelle/parsing_cocci/safe_for_multi_decls.mli

## Purpose
`safe_for_multi_decls.mli` exposes the pass that annotates semantic rules with declaration-safety information for multi-declaration handling.

## Important APIs/data structures
- `safe_for_multi_decls : Ast_cocci.rule_with_metavars list -> Ast_cocci.rule_with_metavars list`

## Control flow
- The interface presents the pass as a structural transformation over rules paired with their metavariable environments.

## Dependencies
- Publicly depends on `Ast_cocci.rule_with_metavars`.

## Integration points
- Intended for use in the semantic-processing pipeline before later transformation stages consume safety annotations.

## Risks
- The interface does not expose the fact that only `Ast.CocciRule` values are rewritten while script rules are passed through unchanged.

## Test/build signals
- Typechecking is enough for API compatibility; semantic tests need to observe safety annotations downstream.
