# Research: sources/coccinelle/parsing_cocci/arity.mli

## Purpose
This interface exports the minus-side arity normalization pass for AST0 semantic-patch rules.

## Important APIs/Data Structures
- `minus_arity : Ast0_cocci.rule -> Ast0_cocci.rule`: rewrites a parsed rule so optionality is made explicit and arity constraints are normalized.

## Control Flow
- The API implies a whole-rule transform rather than fine-grained helpers.
- Callers are expected to treat arity normalization as a pipeline stage, not as a configurable service.

## Dependencies
- `Ast0_cocci.rule`: the transform domain and result type.

## Integration Points
- Suitable immediately after AST0 parsing and before downstream matching or analysis that expects `Opt*` nodes and consistent arity metadata.
- The narrow interface keeps implementation details such as warnings, failures, and traversal strategy private.

## Risks
- Because only a whole-rule function is exported, callers cannot reuse internal logic for partial normalization.
- Any future need to distinguish warnings from hard errors would require expanding the interface beyond a pure `rule -> rule` mapping.

## Test/Build Signals
- Build success requires `arity.ml` to implement this symbol with the declared type.
- Runtime validation is indirect and shows up through downstream acceptance of normalized rules rather than through explicit tests in this interface.

