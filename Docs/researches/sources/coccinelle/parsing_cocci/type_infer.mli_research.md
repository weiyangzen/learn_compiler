# Research: sources/coccinelle/parsing_cocci/type_infer.mli

## Purpose
`type_infer.mli` exposes the AST0 type-propagation pass used to annotate parsed SmPL rules with inferred types.

## Important APIs/data structures
- `val type_infer : Ast0_cocci.rule -> unit`
- The `unit` return type makes clear that the pass works by mutating annotations on the existing AST0 tree rather than returning a rebuilt copy.

## Control flow
- Callers invoke the pass once over a whole rule after parsing and before type-sensitive consumers run.

## Dependencies
- Depends on `Ast0_cocci.rule`.

## Integration points
- Intended to precede matching, isomorphism application, or diagnostics that inspect AST0 type annotations.

## Risks
- Because the interface exposes mutation rather than a transformed copy, callers must avoid assuming AST sharing is side-effect free.

## Test/build signals
- Build-time signature checks are simple.
- Behavioral validation comes from downstream passes observing populated type annotations.
