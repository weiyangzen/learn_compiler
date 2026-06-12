# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/varargs-7.c

## Purpose
This file stresses variadic handling when a large number of fixed vector arguments precede one variadic vector and one variadic scalar. It targets the edge where argument registers are exhausted.

## Important APIs/data structures
- `varargsn001` takes 13 fixed `vector unsigned int` parameters, then variadic `vector unsigned int` and `int`.
- Locals `i1` through `i14` plus `i15` capture each argument position.
- Each retrieved value has a distinct expected constant.

## Control flow
- `test()` calls `varargsn001` with vectors `{1}` through `{14}` and trailing `15`.
- `varargsn001` copies the fixed arguments, starts a `va_list` after `p13`, retrieves `i14` and `i15`, and validates all values.

## Dependencies
- Depends on `harness.h` and `<stdarg.h>`.
- Requires correct register/stack transition handling for many vector fixed arguments.

## Integration points
- Strong ABI coverage for the vector argument spill threshold.
- The trailing scalar after the variadic vector checks that list advancement remains aligned.

## Risks
- Focused solely on one vector type and one call shape.
- It tests retrieval correctness but not text formatting or aggregate packaging.

## Test/build signals
- Runtime pass requires all fifteen value checks to succeed.
