# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-15.c

## Purpose
This compile-only SSE/SSE2 test covers a small set of immediate-operand intrinsics that were excluded from the larger umbrella tests.

## Important APIs/Data Structures
Important intrinsics are `_mm_shuffle_ps`, `_mm_extract_pi16`, `_mm_insert_pi16`, `_mm_shuffle_pi16`, `_mm_prefetch`, `_mm_slli_si128`, and `_mm_srli_si128`.

## Control Flow
Each helper function invokes one immediate-taking intrinsic with a constant argument and returns or consumes the result. There is no runtime validation; the value is in proving these wrappers compile successfully under optimization.

## Dependencies
It depends on `<xmmintrin.h>` and SSE/SSE2 support.

## Integration Points
This file acts as targeted supplemental coverage for intrinsic wrappers that need immediates and were not exercised in the broad header tests.

## Risks
Because there are no assembly scans or runtime checks, the test only proves successful compilation, not instruction quality or semantic execution.

## Test/Build Signals
Success is compile-only completion with `-O2 -msse -msse2`.
