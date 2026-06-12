# Research: sources/coccinelle/parsing_cocci/simple_assignments.mli

## Purpose
`simple_assignments.mli` exposes the `Ast0` rewriting pass that annotates assignments as simple-initializer-compatible.

## Important APIs/data structures
- `simple_assignments : Ast0_cocci.rule -> Ast0_cocci.rule`

## Control flow
- The signature indicates a whole-rule transformation over the pre-semantic `Ast0` representation.

## Dependencies
- Publicly depends on `Ast0_cocci.rule`.

## Integration points
- This pass fits into the parser normalization pipeline before `Ast0` is translated into semantic `Ast`.

## Risks
- The interface does not communicate that the primary effect is setting a boolean inside assignment nodes, so callers need out-of-band knowledge of the semantic impact.

## Test/build signals
- Typechecking covers API compatibility; semantic tests should parse rules and inspect assignment flags or matching behavior.
