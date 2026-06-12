# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/sse-minps-2.c

## Purpose
Run test for x86 SSE intrinsic compatibility on the PowerPC backend. This file is one intrinsic-level compatibility test in the SSE-on-PowerPC matrix. It is a runnable testsuite case, so success depends on executing the compiled artifact under the encoded target constraints.

## Important APIs/Data Structures
Defined functions: __m128. Builtin surface: __builtin_memcmp, __builtin_nanf. Preprocessor controls include NO_WARN_X86_INTRINSICS.

## Control Flow
Control flow is organized around helper routine(s) __m128; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended. The file contains 1 explicit loop construct(s), which signals repeated data-path processing such as vector walks, reciprocal checks, or exhaustive pattern instantiation.

## Dependencies
Listed-source dependencies: sources/gcc/gcc/testsuite/gcc.target/powerpc/sse-check.h. System/header dependencies: xmmintrin.h. Harness dependencies: modes=run; options=-O3 -mvsx -Wno-psabi; extra_options=-mdejagnu-cpu=power8; requires=p8vector_hw.

## Integration Points
Its main integration point is composition with sources/gcc/gcc/testsuite/gcc.target/powerpc/sse-check.h. It also integrates the x86 intrinsic compatibility headers that GCC exposes on PowerPC, with result validation delegated to the local SSE harness when present.

## Risks
Runtime validation fails hard via `abort`, so even small semantic drift in folding or instruction selection will surface immediately.

## Test/Build Signals
Build/test signals come from these directives: modes=run; options=-O3 -mvsx -Wno-psabi; extra_options=-mdejagnu-cpu=power8; requires=p8vector_hw. Although the runtime entry point may come from an included harness header, passing still requires a successful run under the encoded target constraints.

