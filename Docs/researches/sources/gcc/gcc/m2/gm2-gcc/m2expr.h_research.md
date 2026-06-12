# Research: sources/gcc/gcc/m2/gm2-gcc/m2expr.h

## Purpose
`m2expr.h` is the C/C++ declaration surface for gm2’s expression builder. It exposes the large set of helper routines implemented in `m2expr.cc`.

## Important APIs/data structures
- The header groups naturally into:
  - constant conversion/parsing helpers,
  - arithmetic builders and checked variants,
  - set, shift, and rotate builders,
  - comparison builders,
  - aggregate/address/reference builders,
  - size and constant-value helpers,
  - initialization via `m2expr_init`.
- Everything operates on GCC `tree` and `location_t`, preserving direct access to the GCC IR.
- The API includes both pure-expression functions and statement-generating void helpers such as `m2expr_BuildLogicalShift`, `m2expr_BuildLogicalRotate`, and `m2expr_BuildBinarySetDo`.

## Control flow
- No implementation flow lives here.
- The signature set reveals two design patterns:
  1. expression-returning wrappers over GCC tree codes,
  2. void helpers that emit statements or mutate externally managed tree structures.

## Dependencies
- Requires prior visibility of GCC front-end types and enums such as `tree`, `location_t`, and `enum tree_code`.
- Mirrors the Modula-2-facing interface in `m2expr.def`.

## Integration points
- This header is central to gm2 implementation code; many other modules include it to avoid manipulating GCC trees directly.
- It defines the stable include-level contract for range checks, bit operations, constant parsing, and dialect-sensitive arithmetic.

## Risks
- The API is very broad, making discoverability and misuse difficult.
- Naming is inconsistent in places (`BuildLRL` vs `BuildLRotate`, `needconvert` vs `needsconvert`), reflecting organic growth.
- Because some declarations correspond to helpers with side effects rather than pure values, callers must know semantic behavior from the implementation or comments alone.

## Test/build signals
- No tests in the header.
- Build issues here would cascade widely because so much of gm2 depends on this declaration surface.
