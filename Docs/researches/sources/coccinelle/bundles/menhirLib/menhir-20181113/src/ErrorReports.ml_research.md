# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/ErrorReports.ml

## Purpose
Provides a tiny sliding buffer for the last two token positions so syntax-error reports can say "before" or "after" meaningful text.

## Important APIs/data structures
`'a content` is a three-state buffer (`Zero`, `One`, `Two`). `'a buffer` is a mutable reference to that state. Public helpers are `wrap`, `show`, and `last`.

## Control flow
`wrap` allocates an initially empty buffer and returns a lexer wrapper. Each wrapped lexer call forwards to the original lexer, then records `(lex_start_p, lex_curr_p)` via `update`. `show` formats the current buffer contents into a human-readable relation to the failure point; `last` extracts the most recent entry.

## Dependencies
Uses `Lexing` positions only; there are no Menhir-specific dependencies beyond intended usage.

## Integration points
This module is a support layer for parser frontends that want better syntax-error messages. It combines naturally with `InputFile.chunk`, which can turn stored positions into source snippets.

## Risks
`show` and `last` assert that the buffer is nonempty. That is sensible for parser error paths, but callers must not invoke them before any token has been read.

## Test/build signals
No explicit tests are embedded. Correctness is easy to probe through parser integrations: wrapped lexers should preserve tokens while improving error location reporting.
