# Research: sources/flex/examples/fastwc/wc1.l

## Purpose
This is the first flex-based `wc` example. It demonstrates a direct, readable lexer that counts words, spaces, newlines, and total characters using simple token classes.

## Important APIs/data structures
- Pattern macros: `ws` and `nonws`.
- `%option main noyywrap` makes the generated scanner standalone.
- Uses global counters `cc`, `wc`, and `lc` declared in the rules section.

## Control flow
- Matches non-whitespace runs as words and increments `wc` plus `cc` by `yyleng`.
- Matches whitespace runs and newlines separately, updating counts.
- On `<<EOF>>`, prints totals and terminates the scanner.

## Dependencies
- Depends on flex rule syntax and generated globals like `yyleng` and `yyterminate()`.

## Integration points
- Acts as the simplest lexer baseline in the fastwc progression.
- Provides a contrast with later files that reduce rule dispatch overhead by matching larger chunks.

## Risks
- More rule dispatches than later versions make it slower on large inputs.
- Semantics are tightly tied to the chosen whitespace definitions.

## Test/build signals
- The “first cut” comment and simple rule set mark this as the pedagogical baseline for later optimizations.
