# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-21.c

## Purpose
Ensures `_BitInt` types are rejected as GNU vector element types for the `vector_size` attribute.

## Important APIs/Data Structures
Typedefs `V1`, `V2`, and optional `V3` apply `__attribute__((vector_size(...)))` to `_BitInt` element types and each carries an expected `dg-error`.

## Control Flow
Declarations only; no functions or runtime control flow.

## Dependencies
Requires `-std=gnu23` and `bitint`, with extra coverage when `__BITINT_MAXWIDTH__ >= 575`.

## Integration Points
Exercises attribute validation and vector-type formation in the frontend.

## Risks
Allowing these invalid vector types would defer failure to later backend stages or silently create unsupported modes.

## Test/Build Signals
Compile-only negative signal via the expected `invalid vector type for attribute 'vector_size'` diagnostics.
