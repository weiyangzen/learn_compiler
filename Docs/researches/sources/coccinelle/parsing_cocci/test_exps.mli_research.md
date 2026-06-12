# Research: sources/coccinelle/parsing_cocci/test_exps.mli

## Purpose
`test_exps.mli` exposes the AST0 pass that annotates test-expression contexts in parsed SmPL rules and in generic AST fragments.

## Important APIs/data structures
- `val process : Ast0_cocci.rule -> Ast0_cocci.rule`
- `val process_anything : Ast0_cocci.anything -> Ast0_cocci.anything`
- The two entry points separate full-rule processing from targeted fragment handling.

## Control flow
- The interface suggests a pure rewrite stage for rules and a fragment-level utility for callers already holding `Ast0_cocci.anything`.

## Dependencies
- Depends on `Ast0_cocci.rule` and `Ast0_cocci.anything`.

## Integration points
- Fits into preprocessing before isomorphism-sensitive matching.
- The fragment API is useful for tooling or subpasses that do not own the whole rule.

## Risks
- The interface does not expose configuration for what counts as a test context, so behavior changes require implementation edits.

## Test/build signals
- Signature consistency is the primary build signal.
- Runtime behavior is verified indirectly through passes that depend on test annotations.
