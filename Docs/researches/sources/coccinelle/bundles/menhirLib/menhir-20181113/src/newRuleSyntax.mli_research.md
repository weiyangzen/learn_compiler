# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/newRuleSyntax.mli

## Purpose
`newRuleSyntax.mli` exposes the desugaring entry point from the new rule syntax to the old parameterized-rule syntax.

## Important APIs/data structures
The single API is `rule : rule -> parameterized_rule` over `Syntax`. The comment carries the key semantic constraint: translation exploits anonymous rules, so it must happen before anonymous-rule elimination.

## Control flow
The interface represents a local lowering pass applied per rule rather than a whole-grammar mutation. Upstream parsers can translate each parsed rule independently.

## Dependencies
It depends on `Syntax` rule and parameterized-rule types.

## Integration points
This signature is the handoff boundary between the stage-2 parser for new syntax and the older grammar-processing pipeline.

## Risks
Even though the API is tiny, the ordering requirement is critical. Calling this too late in the pipeline would make anonymous-rule generation invalid.

## Test/build signals
Build correctness is tied to stage ordering and bootstrap success. Regression cases should include rules using syntax that only the new frontend accepts.
