# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/convert-dfp-round-thread.c

## Purpose
N1150 5.2: Conversions among decimal floating types and between

## Important APIs/Data Structures
- Functions/helpers: do_d64_to_d32, do_d128_to_d32, do_d128_to_d64, downward, DFP_SETROUND, error, puts, exit, printf, tonearest, and 5 more
- Macros: FAILURE
- Decimal types under test: _Decimal32, _Decimal64, _Decimal128

## Control Flow
Runtime-driven test. Helpers `do_d64_to_d32, do_d128_to_d32, do_d128_to_d64, downward, DFP_SETROUND, error, puts, exit, and 6 more` prepare conversions or worker routines; `main` initializes pthread/barrier state, starts worker threads, releases them in a controlled order, and aborts on any mismatch or thread API failure.

## Dependencies
- Compiler options: -std=gnu99 -D_GNU_SOURCE -pthread.
- Effective-target requirements: error_h.
- Includes: pthread.h, error.h, stdlib.h, stdio.h, stddef.h, dfp-round.h, stdio.h.

## Integration Points
- Consumes in-manifest helper/source fixtures: dfp-round.h.
- Exercises decimal floating-point runtime exception and rounding integration through libdfp/fenv-style hooks used by GCC's generated code.

## Risks
- Threaded tests are vulnerable to scheduler-sensitive mistakes in per-thread rounding state or synchronization ordering.
- A libc or target without the required pthread/fenv support will skip the test rather than expose the compiler behavior.

## Test/Build Signals
- Active options: -std=gnu99 -D_GNU_SOURCE -pthread.
- Requires error_h.
- Runtime success is encoded as reaching program exit without `__builtin_abort`/`abort`.
