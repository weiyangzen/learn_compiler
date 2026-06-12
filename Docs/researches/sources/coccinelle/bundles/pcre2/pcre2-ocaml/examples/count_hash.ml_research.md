# Research: sources/coccinelle/bundles/pcre2/pcre2-ocaml/examples/count_hash.ml

## Purpose
Tiny word-frequency example demonstrating line iteration and splitting with the PCRE2 bindings.

## Important APIs/Data Structures
- Mutable `Hashtbl` from strings to `int ref`.
- `Pcre2.foreach_line` streams stdin line by line.
- `Pcre2.split` tokenizes each line.

## Control Flow
For each input line, the program splits the line into tokens, increments per-token counters, then iterates over the hash table to print counts.

## Dependencies
Depends on `Hashtbl` and `Pcre2` convenience functions.

## Integration Points
Shows the simplest streaming usage pattern for `foreach_line` plus split-driven tokenization.

## Risks
Output ordering is hash-table iteration order, so it is nondeterministic. The default `Pcre2.split` behavior may surprise users because unspecified patterns imply whitespace handling.

## Test/Build Signals
The example is validated manually by feeding input and checking that counts accumulate as expected.
