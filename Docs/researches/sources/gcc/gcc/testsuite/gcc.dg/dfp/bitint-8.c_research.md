# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/bitint-8.c

## Purpose
PR c/102989

## Important APIs/Data Structures
- Functions/helpers: __attribute__, tests192_32, testu192_32, tests192_64, testu192_64, tests192_128, testu192_128, tests575_32, testu575_32, tests575_64, and 7 more
- Decimal types under test: _Decimal32, _Decimal64, _Decimal128
- Wide integer types under test: _BitInt(192), unsigned _BitInt(192), _BitInt(575), unsigned _BitInt(575)
- Builtins used: __builtin_abort, __builtin_infd32, __builtin_nand32, __builtin_infd64, __builtin_nand64, __builtin_infd128, __builtin_nand128

## Control Flow
Runtime-driven test. Helper functions `__attribute__, tests192_32, testu192_32, tests192_64, testu192_64, tests192_128, testu192_128, tests575_32, and 8 more` isolate the conversion or classification operation under test; `main` feeds boundary values through them and aborts if any result or exception state differs from the expected one.

## Dependencies
- Compiler options: -std=c23.
- Effective-target requirements: bitint, fenv_exceptions.
- Includes: fenv.h.

## Integration Points
- Exercises decimal-floating builtins and generic builtin resolution in the front end and constant folder.

## Risks
- Boundary conversion bugs can show up only for very large magnitudes, tie-to-even cases, or non-canonical decimal encodings, so these tests are sensitive to off-by-one rounding and saturation errors.
- Representation checks that use `__builtin_memcmp` or raw unions will also catch canonicalization regressions, not just numeric mismatches.

## Test/Build Signals
- Active options: -std=c23.
- Requires bitint, fenv_exceptions.
- Runtime success is encoded as reaching program exit without `__builtin_abort`/`abort`.
