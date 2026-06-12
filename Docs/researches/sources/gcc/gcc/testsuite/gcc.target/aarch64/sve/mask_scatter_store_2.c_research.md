# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mask_scatter_store_2.c

## Purpose
Exercises masked SVE vectorization for the `mask_scatter_store` pattern, focusing on predication plus the expected structured, gather, scatter, or masked memory operations. The active DejaGNU mode is `assemble`. Compilation is driven with `-O2 -ftree-vectorize -ffast-math --save-temps`.

## Important APIs/Data Structures
- Macros: `INDEX32`, `INDEX64`.
- Assembly operations under test: `ld1w` (word SVE load), `st1w` (word store), `ld1d` (doubleword SVE load), `st1d` (doubleword store).

## Control Flow
- The translation unit imports companion test code via `mask_scatter_store_1.c` and then adds extra scan or runtime checks around that implementation.
- Final `scan-assembler` directives (8 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- Companion source dependency: `mask_scatter_store_1.c`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -ftree-vectorize -ffast-math --save-temps`.
- Target gating: `aarch64_asm_sve_ok`.

## Integration Points
- This file integrates with its included implementation by reusing the same function bodies and layering either hardware execution checks or alternate assembly expectations on top.
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- Optimization-policy flags are part of the contract here; changes in vectorizer cost modeling or floating-point legality can invalidate the expected instruction mix.
- Masked vectorization tests are sensitive to profitability heuristics and predication strategy changes, not just correctness.

## Test/Build Signals
- Mode: `assemble`.
- Options: `-O2 -ftree-vectorize -ffast-math --save-temps`.
- Assembler checks: `ld1w`, `st1w`, `ld1d`, `st1d` across 8 final scan directives.
