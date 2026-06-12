# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mask_struct_store_2_run.c

## Purpose
Acts as a runtime harness for a companion compile-only vectorization test by including the implementation file and checking computed results on SVE hardware. The active DejaGNU mode is `run`. Compilation is driven with `-O2 -ftree-vectorize -ffast-math --param aarch64-vect-compare-costs=0`.

## Important APIs/Data Structures
- Macros: `N`, `TEST_LOOP`.
- Defined entry points/helpers: `main`.

## Control Flow
- The translation unit imports companion test code via `mask_struct_store_2.c` and then adds extra scan or runtime checks around that implementation.
- It contains 3 explicit loops that supply the vectorizer or code-generation pattern under test.
- It contains 1 explicit conditional branch that drive predication, masking, or select-style lowering.
- Inline asm is used to pin code generation through 2 `asm volatile` barriers.
- Runtime validation ends in `__builtin_abort` on mismatch, so success depends on computed values as well as successful compilation.

## Dependencies
- Companion source dependency: `mask_struct_store_2.c`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -ftree-vectorize -ffast-math --param aarch64-vect-compare-costs=0`.
- Target gating: `aarch64_sve_hw`.

## Integration Points
- This file integrates with its included implementation by reusing the same function bodies and layering either hardware execution checks or alternate assembly expectations on top.
- The `main` function is the direct integration point with the GCC testsuite runner: success returns `0`, while mismatches abort the process.

## Risks
- Optimization-policy flags are part of the contract here; changes in vectorizer cost modeling or floating-point legality can invalidate the expected instruction mix.
- Runtime harnesses sample only specific data layouts, so they can miss regressions that do not affect the chosen inputs.
- Inline asm constraints intentionally pin code generation and can become fragile if register allocation or constraint handling changes.

## Test/Build Signals
- Mode: `run`.
- Options: `-O2 -ftree-vectorize -ffast-math --param aarch64-vect-compare-costs=0`.
- Runtime signal: abort-on-mismatch via `__builtin_abort`.
