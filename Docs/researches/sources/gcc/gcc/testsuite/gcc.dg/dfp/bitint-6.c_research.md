# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/bitint-6.c

## Purpose
PR c/102989

## Important APIs/Data Structures
- Functions/helpers: __attribute__, tests192, testu192, tests575, testu575, main, __builtin_abort
- Macros: CHECK
- Decimal types under test: _Decimal128
- Wide integer types under test: _BitInt(192), unsigned _BitInt(192), _BitInt(575), unsigned _BitInt(575)
- Builtins used: __builtin_memcmp, __builtin_abort

## Control Flow
Runtime-driven test. Helper functions `__attribute__, tests192, testu192, tests575, testu575, __builtin_abort` isolate the conversion or classification operation under test; `main` feeds boundary values through them and aborts if any result or exception state differs from the expected one.

## Dependencies
- Compiler options: -O2 -std=c23 -pedantic-errors.
- Effective-target requirements: bitint.

## Integration Points
- Exercises decimal-floating builtins and generic builtin resolution in the front end and constant folder.

## Risks
- Boundary conversion bugs can show up only for very large magnitudes, tie-to-even cases, or non-canonical decimal encodings, so these tests are sensitive to off-by-one rounding and saturation errors.
- Representation checks that use `__builtin_memcmp` or raw unions will also catch canonicalization regressions, not just numeric mismatches.

## Test/Build Signals
- Active options: -O2 -std=c23 -pedantic-errors.
- Requires bitint.
- Runtime success is encoded as reaching program exit without `__builtin_abort`/`abort`.
