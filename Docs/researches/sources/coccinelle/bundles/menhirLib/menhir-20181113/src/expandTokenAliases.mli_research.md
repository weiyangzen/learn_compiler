# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/expandTokenAliases.mli

## Purpose
Declares the preprocessing pass that rewrites token aliases out of partial grammars.

## Important APIs/Data Structures
- `val dealias_grammars : partial_grammar list -> partial_grammar list`.

## Control Flow
The signature indicates a whole-list transformation, which matches the need to resolve aliases across grammar-file boundaries.

## Dependencies
Depends only on `Syntax.partial_grammar` in the public API.

## Integration Points
Front-end code can run alias expansion as an isolated transformation before later normalization passes.

## Risks
The signature does not expose whether alias declarations remain in the output, so callers must rely on module documentation or implementation behavior.

## Test/Build Signals
Compile-time checks are minimal; runtime validation comes from preprocessing grammars that use quoted token aliases.
