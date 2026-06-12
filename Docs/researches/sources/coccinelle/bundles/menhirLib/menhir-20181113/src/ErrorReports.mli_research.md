# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/ErrorReports.mli

## Purpose
Documents the minimal public API for error-location buffering around lexers.

## Important APIs/data structures
Keeps `'a buffer` abstract and exposes `wrap`, `show`, and `last`. `wrap` returns both a buffer and a replacement lexer.

## Control flow
There is no executable logic here. The signature makes the intended lifecycle explicit: create via `wrap`, populate by lexing, inspect with `show` or `last` on error.

## Dependencies
Imports `Lexing` because the wrapped lexer interface is position-based.

## Integration points
Frontends can depend on this interface without seeing the mutable two-slot representation in `ErrorReports.ml`.

## Risks
The signature warns indirectly about preconditions: `show` and `last` require a nonempty buffer, but the abstract type does not enforce that statically.

## Test/build signals
Interface compatibility with `ErrorReports.ml` and downstream parser/error-reporting callers is the only build signal in this file.
