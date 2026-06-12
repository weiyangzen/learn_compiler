# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/varargs-5.c

## Purpose
This test validates mixed fixed and variadic argument handling for a struct-like value pattern containing `int`, `double`, another `int`, and a `vector signed int`.

## Important APIs/data structures
- `n025` names the aggregate shape under discussion, though the values are carried as separate function parameters rather than a direct struct argument.
- `varargsn025(int p1, double p2, ...)` reads a trailing `int` and `vector signed int` from `va_list`.
- `varlistn025` performs the same extraction from a forwarded `va_list`.

## Control flow
- `test()` calls `varargsn025` with fixed `int` and `double`, followed by a variadic `int` and vector.
- `varargsn025` reads the payload twice by reinitializing the list, checks both local copies, then restarts and forwards the list to `varlistn025`.
- The helper repeats the validation.

## Dependencies
- Depends on `harness.h` and `<stdarg.h>`.
- Uses `vec_all_eq` for the vector field and scalar equality for the rest.

## Integration points
- Exercises ABI handling when scalar fixed parameters precede mixed scalar/vector variadic values.
- Complements the `vector float` varargs cases with a signed-int vector family.

## Risks
- Narrow to one argument shape and one vector type.
- Asserts exact scalar constants, so any caller-side literal issue would also fail the test.

## Test/build signals
- Runtime pass requires all field checks in both `varargsn025` and `varlistn025`.
