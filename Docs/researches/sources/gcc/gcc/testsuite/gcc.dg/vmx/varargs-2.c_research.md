# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/varargs-2.c

## Purpose
This test stresses retrieval of many `vector float` arguments from a variadic function, including enough values to exercise register-to-stack transition behavior.

## Important APIs/data structures
- `varargsn003(vector float p1, vector float p2, vector float p3, ...)` receives 15 vector-float values and one trailing `int`.
- Local variables `i1` through `i15` and `i16` capture the fixed and variadic values.
- Each is checked against an exact constant with `check(...)`.

## Control flow
- `test()` calls `varargsn003` with 15 known vectors plus one int.
- `varargsn003` starts a `va_list`, copies the fixed parameters, retrieves the remaining vectors and int with `va_arg`, and validates every value.

## Dependencies
- Depends on `harness.h` and `<stdarg.h>`.
- Relies on correct ABI classification for many vector-float arguments in a single variadic call.

## Integration points
- Targets PowerPC VMX varargs logic under high argument count, not just simple one- or two-argument cases.
- The trailing scalar `int` ensures mixed-type continuation after many vector extractions.

## Risks
- Exact floating constants are large integer-like values represented as floats, so the test assumes precise construction of those literals.
- Focuses on retrieval order and location, not on printing or structural layout.

## Test/build signals
- Runtime pass requires every `check` in `varargsn003` to hold.
- Failure localizes quickly because each retrieved argument has a unique label.
