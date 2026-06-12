# Research: sources/coccinelle/parsing_c/semantic_c.mli

## Purpose
`semantic_c.mli` publishes the semantic-analysis exception shared by the parsing C subsystem.

## Important APIs/data structures
- `exception Semantic of string * Common.parse_info`: public exception signature with message and parse location.

## Control flow
- The interface has no runtime control flow.
- Its role is to ensure consumers can reference and catch the `Semantic` exception by name.

## Dependencies
- `Common.parse_info`.

## Integration points
- Used by semantic/type-related modules that need a common exception surface.
- Couples directly to `semantic_c.ml`, which provides the implementation declaration.

## Risks
- The interface is minimal; there is no structured error taxonomy beyond free-form strings.

## Test/build signals
- Build-time interface checking is the only immediate signal.
