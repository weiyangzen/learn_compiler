# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-14.c

## Purpose
This compile-only companion to `sse-13.c` performs the same broad intrinsic-wrapper materialization test but at `-O0`, where many immediate-operand intrinsics are macros instead of inline functions.

## Important APIs/Data Structures
The file includes `<mm_malloc.h>` and `<x86intrin.h>`, defines away `extern` and `__inline`, and introduces macro families `test_0` through `test_4v` to generate wrapper functions for intrinsics requiring immediates.

## Control Flow
Each `test_*` macro emits a small wrapper function that calls one intrinsic with fixed immediate values. By compiling the large generated set without optimization, GCC verifies that macro-based intrinsics and their builtin expansions remain valid in non-optimized builds.

## Dependencies
It depends on the same broad feature-option matrix as `sse-13.c`, plus the intrinsic headers and DejaGnu's `bind_pic_locally` add-option.

## Integration Points
This file closes the coverage gap left by `sse-13.c`: some intrinsics behave differently at `-O0`, so both optimized and unoptimized materialization paths are tested.

## Risks
The source is extremely macro-dense and long. It is easy for header or builtin signature churn to create noisy failures unrelated to the original intent.

## Test/Build Signals
Success is compile-only completion at `-O0` with no implicit-function or builtin signature errors across the generated intrinsic wrappers.
