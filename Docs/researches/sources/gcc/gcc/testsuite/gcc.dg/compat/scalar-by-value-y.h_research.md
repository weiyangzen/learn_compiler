# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/scalar-by-value-y.h

## Purpose
Defines the fixed and variadic scalar validators used by the positional scalar-by-value ABI tests.

## Important APIs/Data Structures
Key macros include `va_list`, `va_start`, `va_arg`, `va_end`, `TEST_FUNCS`. The file mainly works through extern entry points such as `abort`. `TEST_FUNCS` expands into concrete validators; under `USE_MEMCMP` it compares whole-object representations instead of using scalar equality.

## Control Flow
The header participates by macro expansion rather than normal control flow. Including TUs bind concrete types and constants, then expand the macro-generated fixed-arity and variadic call shapes.

## Dependencies
Direct includes: `stdarg.h`.

## Integration Points
It is a shared helper consumed by sibling files in the `scalar-by-value` test family, not a standalone executable test.

## Risks
Variadic paths are a common failure surface here because the ABI can classify fixed and variadic arguments differently.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build. Runtime success is signaled by completing without `abort` and, for debug-enabled runs, without incrementing the shared failure state.
