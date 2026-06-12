# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-vararg-1.c

## Purpose
ABI regression test for AVX512-FP16 varargs handling. It verifies that `_Float16`, `__m128h`, `__m256h`, `__m512h`, and mixed non-FP16 vector arguments survive passage through `...` and `va_arg` without corruption.

## Important APIs/Data Structures
Defined or emphasized types include `m256h`. Compiler builtins used include `__builtin_memcmp`. Key macros shaping the test are `DO_TEST`, `AVX512FP16`. Entry points and helpers are `__attribute__`, `do_test`.

## Control Flow
The test seeds globals with known values, passes a mixed register/stack argument list through a variadic function, retrieves the tail arguments with `va_arg`, and finishes with `assert`/`memcmp` checks. Variants differ in whether `va_arg` happens directly in the top-level callee or in a helper that receives the active `va_list`.

## Dependencies
Direct headers: `<stdarg.h>`, `<assert.h>`, `"avx512-check.h"`. The `avx512*-check.h` harness gates execution on hardware support and provides the `DO_TEST` integration convention used across GCC target tests. Runtime validation uses `assert` or explicit `abort` checks rather than a bespoke test framework. Vararg cases depend on the C ABI rules exposed through `va_list`, `va_start`, `va_arg`, and `va_end`.

## Integration Points
The test is integrated into the GCC testsuite through `dg-do`, `dg-options`, and `dg-final` directives, so its primary consumer is DejaGnu rather than production code. Runtime variants execute only when the target reports AVX512-FP16 support, linking their pass/fail result directly to target feature detection and emulator/hardware correctness.

## Risks
Vararg ABI tests are architecture-sensitive. Small calling convention changes, padding rules, or register save area handling can invalidate expectations in ways that are hard to diagnose from a single failing `memcmp`.

## Test/Build Signals
Directive summary: `/* { dg-do run } */` `/* { dg-require-effective-target avx512fp16 } */` `/* { dg-options "-mavx512fp16" } */` A passing run means the executable completed without triggering `abort`/`assert`; there is no textual golden output.
