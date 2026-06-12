# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-vucomisd-pr106113-2.c

## Purpose
- This file is a GCC x86 testsuite `run` wrapper that re-runs `sse2-ucomisd-pr106113-2.c` under AVX enablement for the `vucomisd` operation family.
- It exists to prove that the legacy SSE test logic still behaves correctly when the target requires AVX encodings and the AVX-specific check harness.

## Important APIs/data structures
- Preprocessor surface: CHECK_H, TEST.
- The wrapper contract is the `CHECK_H`/`TEST` macro pair plus the included sibling source `sse2-ucomisd-pr106113-2.c`.

## Control flow
- Compilation starts by defining the AVX-specific harness macros, then the preprocessor pulls in the older SSE test body so its existing `main`/test logic is rebuilt for AVX.
- At runtime the included body executes exactly as before, but it now reaches the AVX check header selected by `CHECK_H`.

## Dependencies
- Target gating: avx.
- Compilation options: "-O2 -mavx".
- Direct includes: sse2-ucomisd-pr106113-2.c.
- The AVX cases depend on GCC’s x86 testsuite harness plus the corresponding AVX enable flags (`-mavx`, sometimes `-mfpmath=sse`, `-mno-avx2`, or tuning switches).

## Integration points
- This file integrates AVX mode with pre-existing SSE regression bodies by swapping in `avx-check.h` while reusing the older test implementation unchanged.

## Risks
- Because the behavioral core is imported from a sibling SSE file, this wrapper can miss AVX-only issues if the included source stops stressing AVX-specific register or encoding differences.

## Test/build signals
- File variant: 128-bit or scalar-width, numbered regression variant.
- Testsuite mode: run.
- Effective-target requirements: avx.
