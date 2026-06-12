# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/varargs-1.c

## Purpose
This file tests that VMX vector arguments can be passed through fixed and variadic function interfaces and recovered with `va_arg` in the correct order.

## Important APIs/data structures
- `typedef vector unsigned int T;` is the vector payload type.
- `printx(T)` exposes lane values through a union and prints them.
- `f1`, `f2`, and `f3` read vector arguments from `va_list`; `f4` takes only fixed vector parameters.
- `dg-output` directives encode the required print order.

## Control flow
- `main()` calls `f4`, `f3`, `f2`, and `f1` with sequences of known vectors.
- Each function prints its fixed arguments first, then any variadic vectors retrieved with `va_arg`.
- The test passes if the output lines appear exactly as directed.

## Dependencies
- Depends on `<altivec.h>`, `<stdarg.h>`, and `<stdio.h>`.
- Uses union-based lane extraction to make vector contents visible in text output.

## Integration points
- Direct ABI regression test for vector handling in variadic argument lists.
- The progression from fixed-only to fully variadic forms isolates where argument classification could fail.

## Risks
- Uses textual output comparison, so formatting changes would fail the test even if argument passing remained correct.
- Only `vector unsigned int` is covered.

## Test/build signals
- Runtime output must match the twelve `dg-output` expectations in order.
- No harness helper is used; stdout is the oracle.
