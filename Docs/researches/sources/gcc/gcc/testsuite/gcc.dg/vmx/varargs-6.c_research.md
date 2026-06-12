# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/varargs-6.c

## Purpose
This is a smaller companion to `varargs-5.c` that verifies one pass through a mixed `int`, `double`, variadic `int`, and variadic `vector signed int` sequence.

## Important APIs/data structures
- `n025` holds `int m1`, `double m2`, `int m3`, and `vector signed int m4`.
- `varargsn025` reconstructs that pattern from fixed and variadic parameters.
- `check(...)` validates each recovered field.

## Control flow
- `test()` calls `varargsn025` with one known value set.
- `varargsn025` starts a `va_list`, recovers the trailing `int` and vector, and checks the assembled local struct fields.

## Dependencies
- Depends on `harness.h` and `<stdarg.h>`.
- Requires correct ABI retrieval for `vector signed int` from `va_arg`.

## Integration points
- Provides a minimized regression case for the same mixed scalar/vector varargs path covered more broadly in `varargs-5.c`.

## Risks
- Because it is minimal, it does not probe repeated list traversal or helper forwarding.
- Only one vector family is exercised.

## Test/build signals
- Runtime pass through the field equality checks in `varargsn025`.
