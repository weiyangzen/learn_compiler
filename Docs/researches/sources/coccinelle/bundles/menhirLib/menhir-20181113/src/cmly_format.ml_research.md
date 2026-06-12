# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/cmly_format.ml

## Purpose
This module defines the concrete serialized OCaml value stored in `.cmly` files.

## Important APIs/Data Structures
- Integer aliases identify `terminal`, `nonterminal`, `production`, `lr0`, and `lr1`.
- Record types describe ranges, attributes, terminal/nonterminal definitions, productions, LR states, and the top-level `grammar`.
- `type symbol = T of terminal | N of nonterminal` and `type action = { a_expr; a_keywords }` capture cross-links.

## Control Flow
There is no runtime behavior beyond the data layout itself. The records are intentionally array-index friendly so `cmly_write` can serialize efficiently and `cmly_read` can wrap them in richer accessors.

## Dependencies
It depends on `Lexing.position` and `Keyword.keyword` for embedded source locations and action metadata.

## Integration Points
`cmly_write` produces values of type `grammar`; `cmly_read` consumes them and repackages them behind `Cmly_api.GRAMMAR`.

## Risks
Because serialization uses `output_value`/`input_value`, any incompatible structural change to these types is a file-format break tied to Menhir’s version string.

## Test/Build Signals
Round-trip tests between writer and reader are the primary signal. Structural tests should verify array lengths, cross-index validity, and preservation of source-location/attribute metadata.
