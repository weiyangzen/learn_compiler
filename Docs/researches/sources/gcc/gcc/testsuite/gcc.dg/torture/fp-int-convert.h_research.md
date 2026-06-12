# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/fp-int-convert.h

## Purpose
This file tests floating-point and integer conversion semantics for GCC around `fp-int-convert.h`. The focus is exactness, rounding boundaries, overflow reachability, and consistency between compile-time constants and runtime conversions.

## Important APIs/Data Structures
Important APIs and data structures are `TEST_I_F`, `P_OK`, `P_OK1`, `M_OK1`, `M_OK2`, `HVAL0U`, `HVAL1U`, `HVAL0S`, `HVAL1S`, `WVAL0S`, `TEST_I_F_VAL`, `TItype`, `UTItype`. Conversion-heavy tests use volatile temporaries and helper macros so the compiler must materialize the exact path being validated. Types/aggregates: `TItype`, `UTItype`. Macros: `TEST_I_F`, `P_OK`, `P_OK1`, `M_OK1`, `M_OK2`, `HVAL0U`, `HVAL1U`, `HVAL0S`, `HVAL1S`, `WVAL0S`.

## Control Flow
Control flow is mostly a deterministic sweep over boundary values: each case converts from integer to floating type and back, then aborts if precision-preserving cases fail or if edge cases produce the wrong rounded result.

## Dependencies
Direct includes: `limits.h`.

## Integration Points
These tests integrate with target floating-point modes, TImode availability, and shared helpers such as `fp-int-convert.h` that parameterize the active source and destination types across many wrapper files.

## Risks
Risks include backend-specific lowering bugs, differences in library helper selection for large integer modes, and accidental optimization that folds away the intended runtime conversion path.

## Test/Build Signals
This file is exercised in `unspecified` mode. Signals come from `dg-do run` execution, target predicates for trapping or extended precision support, and direct runtime `abort` checks on conversion identities and edge values.
