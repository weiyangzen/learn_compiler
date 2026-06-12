# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/dfp-default-init-3.c

## Purpose
This file validates decimal floating-point support in GCC for `dfp-default-init-3.c`. It focuses on either initialization rules or conversion correctness between `_Decimal*` types and binary floating formats.

## Important APIs/Data Structures
Important APIs and types are `_Decimal128`, along with helper functions none beyond the translation unit itself and byte-level checks like `memcmp` when representation matters. Macros: `TYPE`, `ZEROFP`.

## Control Flow
The control flow either compares converted decimal values against expected tolerances or inspects object representations after different initialization forms, aborting on the first mismatch.

## Dependencies
Direct includes: `dfp-default-init-1.c`. Local test helpers: `dfp-default-init-1.c`.

## Integration Points
Integration points are target decimal-float runtime support, BID versus alternate helper routines, and library or builtin conversion paths selected by the backend. Relevant DejaGnu hooks include `dg-do run `, `dg-require-effective-target dfp `.

## Risks
Risks include mismatched quantum exponent defaults, binary-to-decimal rounding drift, helper-call ABI breakage, and backend assumptions that collapse distinct decimal encodings.

## Test/Build Signals
This file is exercised in `run` mode. Signals come from `dg-require-effective-target` predicates such as `dfp` or `dfprt`, runtime aborts, and sometimes `scan-assembler-times` checks for specific helper routines.
