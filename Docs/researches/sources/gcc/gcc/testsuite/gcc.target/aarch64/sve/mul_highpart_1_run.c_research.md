# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mul_highpart_1_run.c

## Purpose
Acts as a runtime harness for a companion compile-only vectorization test by including the implementation file and checking computed results on SVE hardware. The active DejaGNU mode is `run`. Compilation is driven with `-O2 -ftree-vectorize -fno-vect-cost-model --save-temps`.

## Important APIs/Data Structures
- Macros: `N`, `TEST_LOOP`.
- Defined entry points/helpers: `main`.

## Control Flow
- The translation unit imports companion test code via `mul_highpart_1.c` and then adds extra scan or runtime checks around that implementation.
- It contains 2 explicit loops that supply the vectorizer or code-generation pattern under test.
- It contains 2 explicit conditional branches that drive predication, masking, or select-style lowering.
- Inline asm is used to pin code generation through 1 `asm volatile` barrier.
- Runtime validation ends in `__builtin_abort` on mismatch, so success depends on computed values as well as successful compilation.

## Dependencies
- Companion source dependency: `mul_highpart_1.c`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -ftree-vectorize -fno-vect-cost-model --save-temps`.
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
- Options: `-O2 -ftree-vectorize -fno-vect-cost-model --save-temps`.
- Runtime signal: abort-on-mismatch via `__builtin_abort`.
