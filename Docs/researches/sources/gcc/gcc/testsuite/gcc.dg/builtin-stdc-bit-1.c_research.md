# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-stdc-bit-1.c

## Purpose
Testsuite role: `run`. It is the positive runtime conformance matrix for GCC's stdc bit builtins.

## Important APIs/Data Structures
Defines one helper per C23-style stdc bit builtin and then validates values and result types over many unsigned widths. Defined functions: leading_zeros, leading_ones, trailing_zeros, trailing_ones, first_leading_zero, first_leading_one, first_trailing_zero, first_trailing_one, and 7 more. Notable data/layout artifacts: macros expr_has_type. Harness directives present: dg-do, dg-options.

## Control Flow
The file defines one helper per builtin, then `main` drives a large value-and-type matrix over many unsigned base types, extended `_BitInt` widths, and `_Generic`-based type checks. Failures go directly to `__builtin_abort`.

## Dependencies
Harness dependencies: dg-options=-std=c11.

## Integration Points
It exercises GCC's front-end type checking and builtin expansion for the stdc bit family; the positive file also validates runtime lowering and result types.

## Risks
Main risk is backend or middle-end drift changing builtin folding, inferred sizes, or harness-visible diagnostics.

## Test/Build Signals
Primary mode: run. Key options: -std=c11.
