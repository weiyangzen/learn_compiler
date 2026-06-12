# Research: sources/coccinelle/parsing_cocci/comm_assoc.mli

## Purpose
`comm_assoc.mli` exposes the parser-side normalization pass that applies the commutative/associative isomorphism to a rule body.

## Important APIs/Data Structures
The interface exports `comm_assoc : Ast0_cocci.rule -> string -> string list -> Ast0_cocci.rule`. The parameters reveal that the pass needs the parser rule, the rule name for diagnostics, and the current list of dropped isomorphisms.

## Control Flow
The signature indicates a pure structural rewrite: input rule in, rewritten rule out. The extra `string` and `string list` inputs show that the rewrite is context-sensitive even though it stays within parser AST space.

## Dependencies
The interface depends only on `Ast0_cocci.rule`. It deliberately does not expose any of the internal visitor machinery or operator predicates used by the implementation.

## Integration Points
This is a preprocessing hook for rule normalization before semantic conversion in `ast0toast`. It is especially relevant for pipelines that honor per-rule dropped-isomorphism lists.

## Risks
Because the interface does not name the specific isomorphism or rewrite conditions beyond the function name, misuse is possible if callers assume it is a generic expression simplifier. It is really a targeted semantic-patch normalization pass.

## Test/Build Signals
The interface is stable and narrow. Integration tests should focus on whether dropped-isomorphism configuration suppresses the transformation and whether diagnostics remain tied to the provided rule name.
