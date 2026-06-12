# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/slp-reduc-sad-2.c

## Purpose
Acts as a compile-only loop-aware SLP reduction test regression. The source is meant to drive GCC into a specific vectorizer transformation or dump message without needing to run a binary. It validates loop-aware SLP handling of parallel accumulators or reductions while preserving the required fold order and semantics.

## Important APIs/Data Structures
- Named functions in the file are `x264_pixel_sad_8x8`
- Key file-scope state includes `/* Disabling epilogues until we find a better way to deal with scans. */ /* { dg-additional-options "--param vect-epilogues-nomask=0" } */ /* { dg-do compile } */ /* { dg-require-effective-target vect_usad_char } */ /* With AVX256 or more we do not pull off the trick eliding the epilogue. */ /* { dg-additional-options "-mprefer-avx128" { target { x86_64-*-* i?86-*-* } } } */ typedef unsigned char uint8_t;`.

## Control Flow
- The file contains 1 explicit loop construct(s). A common pattern is setup, one or more target loops that expose SLP candidates, and a final scalar verification loop guarded by `#pragma GCC novector` in executable tests.

## Dependencies
- Target gating depends on `dg-require-effective-target vect_usad_char`
- The testcase also relies on explicit compiler flags or add-options directives such as `dg-additional-options "--param vect-epilogues-nomask=0"`; `dg-additional-options "-mprefer-avx128" { target { x86_64-*-* i?86-*-* } }`.

## Integration Points
- Its main testsuite contract is with GCC vectorizer dumps: the `dg-final` directives check loop counts, SLP pack formation, permutation nodes, or lane-load/store markers after compilation.

## Risks
- The biggest risk is brittleness of dump-based assertions: diagnostics, loop counts, or helper opcodes may change when GCC learns a new but still-correct vectorization strategy.

## Test/Build Signals
- Mode is defined by `dg-do compile`.
- Primary success signals come from `dg-final` dump checks such as `dg-final { scan-tree-dump "vect_recog_sad_pattern: detected" "vect" }`; `dg-final { scan-tree-dump "vectorizing stmts using SLP" "vect" }`; `dg-final { scan-tree-dump-not "access with gaps requires scalar epilogue loop" "vect" }`; `dg-final { scan-tree-dump-times "vectorized 1 loops" 1 "vect" }`
