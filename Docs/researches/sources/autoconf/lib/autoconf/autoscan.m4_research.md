# Research: sources/autoconf/lib/autoconf/autoscan.m4

## Purpose
`autoscan.m4` provides the trace vocabulary that lets macro definitions advertise which configure macros should be suggested when source code references certain functions, headers, identifiers, libraries, programs, or make variables.

## Important APIs/Data Structures
The base macro is `AN_OUTPUT(KIND, WORD, MACROS)`, with convenience wrappers `AN_FUNCTION`, `AN_HEADER`, `AN_IDENTIFIER`, `AN_LIBRARY`, `AN_MAKEVAR`, and `AN_PROGRAM`. These are declarative metadata carriers rather than executable build logic.

## Control Flow
There is effectively no runtime flow: `AN_OUTPUT` expands to nothing. Other macros are thin wrappers that classify their first argument and forward metadata to `AN_OUTPUT` for `autoscan` to consume via tracing.

## Dependencies
It depends on the tracing behavior of `autoscan` and on macros elsewhere in the library choosing to annotate themselves with `AN_*` declarations.

## Integration Points
Files like `a68.m4` and `c.m4` use `AN_MAKEVAR`, `AN_PROGRAM`, and `AN_IDENTIFIER` to register autoscan hints. This is how source-level symbols get mapped back to recommended `configure.ac` snippets.

## Risks
Because the macros are silent during ordinary expansion, missing or incorrect annotations degrade `autoscan` suggestions without affecting normal configure generation. There is also no schema enforcement on the `MACROS` payload beyond convention.

## Test/Build Signals
The relevant signal is `autoscan` output quality: detected functions or tools should map to expected configure macros when these `AN_*` annotations are present and correctly traced.
