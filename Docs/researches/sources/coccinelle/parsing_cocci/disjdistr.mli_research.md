# Research: sources/coccinelle/parsing_cocci/disjdistr.mli

## Purpose
This interface exposes a single normalization pass that distributes disjunctions within parsed SmPL rules, returning a rewritten `rule_with_metavars` list.

## Important APIs/Data Structures
- `disj` is the only public entry point and works on whole rule-with-metavariable bundles rather than isolated AST fragments.

## Control Flow
- The minimal signature hides the fact that the implementation performs a full recursive expansion/deduplication pass over `Ast_cocci`.
- Because the input and output types are identical, callers can insert this pass into the pipeline without changing later interfaces.

## Dependencies
- Interface-level dependency is just `Ast_cocci.rule_with_metavars`.

## Integration Points
- Fits naturally after parsing and before analyses that expect normalized alternation structure, such as free-variable tracking or matching preparation.

## Risks
- The signature does not communicate that expansion may multiply rule alternatives and affect performance significantly.
- Callers may assume a cheap in-place normalization even though the implementation can generate many variants.

## Test/Build Signals
- Interface changes are compile-time visible.
- Behavioral validation should check both semantic preservation and explosion control on nested disjunction inputs.
