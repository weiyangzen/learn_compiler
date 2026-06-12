# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-recip-2.c

## Purpose
Reciprocal/reciprocal-square-root optimization test for `_Float16`. The compile case checks fast-math pattern selection, while the runtime companion confirms optimized and non-optimized paths still agree closely enough.

## Important APIs/Data Structures
Compiler builtins used include `__builtin_sqrtf16`. Key macros shaping the test are `DO_TEST`, `AVX512FP16`, `AVX512VL`, `NO_FAST_ATTR`. Entry points and helpers are `__attribute__`, `scalar_hf_rsqrt_no_fast`, `vector_hf_rcp_no_fast`, `vector_hf_rsqrt_no_fast`, `init`, `check_cond`, `recip_op_test`.

## Control Flow
The runtime driver imports the fast-math implementations, defines non-fast reference entry points, initializes matching input buffers, and compares outputs through a custom tolerance check. The compile companion is just a set of scalar/vector loops whose only job is to trigger reciprocal expansion.

## Dependencies
Direct headers: `"avx512f-check.h"`, `"avx512fp16-recip-1.c"`. The `avx512*-check.h` harness gates execution on hardware support and provides the `DO_TEST` integration convention used across GCC target tests.

## Integration Points
The test is integrated into the GCC testsuite through `dg-do`, `dg-options`, and `dg-final` directives, so its primary consumer is DejaGnu rather than production code. Some runtime drivers include a sibling `.c` file directly, reusing the compile testcase as the implementation under test and tightening coupling between the codegen trigger and the runtime oracle.

## Risks
Fast-math assumptions intentionally relax IEEE semantics; if the compiler changes when those assumptions are applied, this test may expose either a real regression or a test expectation mismatch. Runtime tests usually abort on the first mismatch, which keeps failures crisp but limits postmortem detail unless the file is rebuilt with local debugging instrumentation.

## Test/Build Signals
Directive summary: `/* { dg-do run { target avx512fp16 } } */` `/* { dg-options "-O3 -mavx512fp16 -mavx512vl -ffast-math" } */` A passing run means the executable completed without triggering `abort`/`assert`; there is no textual golden output.
