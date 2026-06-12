# Research: sources/coccinelle/parsing_cocci/semantic_cocci.mli

## Purpose
`semantic_cocci.mli` publishes the shared semantic-error exception for the parsing subsystem.

## Important APIs/data structures
- `exception Semantic of string`

## Control flow
- The interface supports a raise/catch error channel rather than function-based error returns.

## Dependencies
- No external type dependencies beyond built-in strings.

## Integration points
- Consumers throughout the parsing pipeline can depend on one canonical semantic exception type.

## Risks
- String-only exception payloads limit machine-readable diagnostics.

## Test/build signals
- Interface stability is enforced by typechecking; integration tests should confirm callers preserve context when catching and rethrowing.
