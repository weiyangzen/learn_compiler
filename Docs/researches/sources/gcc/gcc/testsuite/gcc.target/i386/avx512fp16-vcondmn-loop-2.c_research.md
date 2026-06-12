# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-vcondmn-loop-2.c

## Purpose
Vectorizer coverage for conditional move loops involving `_Float16`, signed 16-bit, and unsigned 16-bit arrays. The compile half checks compare/mask instruction selection; the runtime half cross-checks vectorized loops against scalar reference loops.

## Important APIs/Data Structures
Key macros shaping the test are `DO_TEST`, `AVX512FP16`, `AVX512VL`, `EMULATE_CONDMOV_LOOP(size,`, `TEST_CONDMOV_LOOP(size,`. Entry points and helpers are `EMULATE_CONDMOV_LOOP`, `check_cond`, `condmov_test`.

## Control Flow
The runtime half initializes arrays, executes a scalar reference loop and the compiled vectorized loop for the same size/type/operator combination, then byte-compares the outputs. A macro expands this sequence across all supported widths and signedness pairings.

## Dependencies
Direct headers: `"avx512f-check.h"`, `"avx512fp16-vcondmn-loop-1.c"`. The `avx512*-check.h` harness gates execution on hardware support and provides the `DO_TEST` integration convention used across GCC target tests.

## Integration Points
The test is integrated into the GCC testsuite through `dg-do`, `dg-options`, and `dg-final` directives, so its primary consumer is DejaGnu rather than production code. Runtime variants execute only when the target reports AVX512-FP16 support, linking their pass/fail result directly to target feature detection and emulator/hardware correctness. Some runtime drivers include a sibling `.c` file directly, reusing the compile testcase as the implementation under test and tightening coupling between the codegen trigger and the runtime oracle.

## Risks
Runtime tests usually abort on the first mismatch, which keeps failures crisp but limits postmortem detail unless the file is rebuilt with local debugging instrumentation.

## Test/Build Signals
Directive summary: `/* { dg-do run { target avx512fp16 } } */` `/* { dg-options "-O2 -mavx512fp16 -mavx512vl -mprefer-vector-width=512" } */` A passing run means the executable completed without triggering `abort`/`assert`; there is no textual golden output.
