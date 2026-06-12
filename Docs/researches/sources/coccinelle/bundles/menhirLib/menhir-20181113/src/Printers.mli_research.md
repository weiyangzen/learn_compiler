# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Printers.mli

## Purpose
Defines the public functor for parser-state debug printing.

## Important APIs/data structures
`Make(I)(User)` exposes the user-provided `print`, `print_symbol`, and optional `print_element` hooks together with helpers for printing symbols, elements, stacks, items, productions, current state, and entire environments.

## Control flow
The signature reflects a layering: the user provides primitive output, and the functor builds structured parser diagnostics on top.

## Dependencies
Depends on `IncrementalEngine.EVERYTHING`.

## Integration points
Useful wherever an inspection-capable generated parser needs textual state dumps without hardcoding I/O.

## Risks
The interface cannot express formatting consistency requirements between `print_symbol` and optional `print_element`.

## Test/build signals
Compilation and human-readable debug output are the practical signals.
