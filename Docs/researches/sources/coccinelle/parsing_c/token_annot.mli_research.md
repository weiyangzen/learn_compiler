# Research: sources/coccinelle/parsing_c/token_annot.mli

## Purpose
`token_annot.mli` defines the public token-annotation API used to attach lightweight pretty-printing hints to token metadata.

## Important APIs/data structures
- `annot_key`: exported marker keys `Exclude_start` and `Exclude_end`.
- `annot_val`: marker payload type `Unit`.
- `annots`: abstract annotation collection type.
- `empty`, `get_annot`, `put_annot`: creation and access/update operations.

## Control flow
- The interface contains no executable control flow.
- It hides the list-based representation of `annots`, allowing the implementation to change without affecting callers.

## Dependencies
- None are explicit in the signature.

## Integration points
- Used by AST/token-producing code to store annotation tags on infos.
- Consumed indirectly by pretty-printing-related code that interprets those tags.

## Risks
- The abstract type hides representation but not semantics; callers still depend on the small fixed key space.
- The API exposes only single-key operations, so batch manipulation is left to callers.

## Test/build signals
- Build-time signature matching is the direct signal.
- Runtime validation is indirect through modules that create or inspect token annotations.
