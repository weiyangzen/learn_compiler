# Research: sources/coccinelle/parsing_c/semantic_c.ml

## Purpose
`semantic_c.ml` defines the shared semantic-analysis exception used by the parsing/type-analysis subsystem.

## Important APIs/data structures
- `exception Semantic of string * Common.parse_info`: carries an error message plus source-location payload.

## Control flow
- There is no executable logic beyond exception definition.
- The file acts as the implementation counterpart for the interface so other modules can raise/catch `Semantic`.

## Dependencies
- `Common.parse_info`: source-position record attached to the exception.

## Integration points
- Intended for semantic/type-analysis code that needs to surface source-aware semantic failures without inventing local exception types.
- Because both `.ml` and `.mli` export the same exception, the name is available consistently to clients across compilation units.

## Risks
- The file provides no helpers for constructing or formatting the exception, so consistency of messages depends on callers.
- If downstream code raises generic exceptions instead, this exception surface may remain underused.

## Test/build signals
- No tests or executable code exist here.
- Build-time signal is limited to interface/implementation agreement on the exception declaration.
