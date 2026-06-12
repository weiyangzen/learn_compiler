# Research: sources/coccinelle/parsing_cocci/commas_on_lists.mli

## Purpose
`commas_on_lists.mli` exposes the parser-side normalization pass that inserts trailing commas into eligible list forms when necessary.

## Important APIs/Data Structures
The interface exports `process : Ast0_cocci.rule -> Ast0_cocci.rule`. That type shows the pass operates on an entire parser rule and returns a rewritten rule of the same shape.

## Control Flow
The single signature implies a pure normalization pass with no extra configuration. Any decision about where commas are added is internal policy, not caller-driven behavior.

## Dependencies
The interface depends only on `Ast0_cocci.rule`, keeping it independent from later semantic AST types.

## Integration Points
This function fits into the parser normalization pipeline before conversion in `ast0toast` and before any stage that relies on stable comma adjacency.

## Risks
Because the interface does not mention that only certain list contexts are touched, callers might overestimate its scope. It is a narrow normalization pass, not a general punctuation fixer.

## Test/Build Signals
The minimal interface keeps build impact small. Integration tests should verify idempotence on already-normalized rules and correct mutation of the specific list forms handled by the implementation.
