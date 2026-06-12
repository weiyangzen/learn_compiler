# Research: sources/coccinelle/parsing_cocci/semantic_cocci.ml

## Purpose
`semantic_cocci.ml` is a minimal shared exception definition module. It centralizes the `Semantic` exception type used to signal semantic errors during parsing and related analyses.

## Important APIs/data structures
- `exception Semantic of string`

## Control flow
- There is no operational control flow; the module exists so other parsing components can raise and match a consistent exception type.

## Dependencies
- No runtime dependencies beyond OCaml’s exception mechanism.

## Integration points
- `parse_aux.ml` raises `Semantic_cocci.Semantic` for invalid inherited metavariables and similar semantic issues.
- `parse_cocci.ml` catches `Semantic_cocci.Semantic` inside `parse_one` and converts it into `SMPLParseError` with source-location context.

## Risks
- The payload is a plain string, so semantic errors have no structured metadata unless callers add context externally.
- Because this module is so small, any future desire for richer diagnostics would require a cross-module exception contract change.

## Test/build signals
- Compile-time linkage is the main signal: many modules reference this exception directly.
- Runtime tests should verify that semantic failures are caught and wrapped correctly by higher-level parsing code.
