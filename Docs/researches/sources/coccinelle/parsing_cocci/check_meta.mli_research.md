# Research: sources/coccinelle/parsing_cocci/check_meta.mli

## Purpose
`check_meta.mli` exposes the single validation entry point for metavariable checking on parser-level rules. It defines the call boundary between rule construction and semantic validation.

## Important APIs/Data Structures
The only exported API is `check_meta`, which takes a rule name, old metavariables, explicitly inherited metavariables, locally declared metavariables, and separate minus and plus `Ast0_cocci.rule` values. The signature makes the module’s role explicit: it compares declaration sets against both sides of a rule rather than validating an already-lowered semantic AST.

## Control Flow
The interface implies a two-phase validation model because minus and plus rules are passed separately. It also shows that inherited metavariables are treated distinctly from ordinary declarations and prior-rule metavariables, which matches the stricter ownership rules enforced by the implementation.

## Dependencies
The signature depends on `Ast_cocci.metavar` and `Ast0_cocci.rule`. That means callers must already have semantic declaration objects available even though the traversed tree is still in parser form.

## Integration Points
This function is designed to be invoked during rule compilation before `ast0toast` converts parser nodes into `Ast_cocci.rule`. The separate declaration lists make it suitable for pipeline stages that already parsed metavariable declarations and inheritance clauses but have not yet finalized the rule body.

## Risks
The narrow interface hides a fair amount of validation policy. Callers must supply the declaration lists in the correct categories; if they pre-merge inherited and local metavariables, the checker cannot enforce the intended distinctions.

## Test/Build Signals
Because the interface is only one function, stability is high at the API level but semantic sensitivity is high at the behavior level. Tests around this module should assert warnings and failure conditions rather than just successful invocation.
