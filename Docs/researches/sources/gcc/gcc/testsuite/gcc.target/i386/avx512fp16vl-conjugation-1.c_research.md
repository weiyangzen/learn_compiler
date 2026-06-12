# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16vl-conjugation-1.c

## Purpose
- This is a compile-only regression test that validates GCC lowering by inspecting emitted code or dumps rather than executing the program.
- It exercises the intrinsic family centered on `_mm256_conj_pch` and related variants through `_mm_maskz_conj_pch`.
- Masked merge and/or mask-zero forms are part of the expected coverage.

## Important APIs/Data Structures
- Primary APIs are Intel vector intrinsics from `<immintrin.h>` or helper macros that expand to them: `_mm256_conj_pch`, `_mm256_mask_conj_pch`, `_mm256_maskz_conj_pch`, `_mm_conj_pch`, `_mm_mask_conj_pch`, `_mm_maskz_conj_pch`.
- Key data structures and types include `__m128h`, `__m256h`, `__mmask8`; these encode vector lanes, masks, or helper unions used for exact lane-by-lane comparisons.

## Control Flow
- Named control points are `test_mm256_conj_pch`, `test_mm_conj_pch`, `test_mm256_mask_conj_pch`, `test_mm_mask_conj_pch`, `test_mm256_maskz_conj_pch`.
- The body is mostly straight-line: construct operands, invoke intrinsics or builtins, and rely on post-compile scans or direct comparisons for validation.

## Dependencies
- Compilation depends on `-O2 -mavx512fp16 -mavx512vl -mavx512dq` so the intended ISA subset, optimization pipeline, and any dump generation are active.
- Direct includes are `immintrin.h`.

## Integration Points
- DejaGnu integration includes 6 assembler scan assertion(s), tying source constructs to exact backend mnemonics, masks, or register widths.
- For compile mode, success is determined after compilation by scan directives, so the integration boundary is the produced assembly or dump file.
- The intrinsic calls validate the full path from Intel header declarations through GCC builtin expansion into i386 backend instruction selection.

## Risks
- Assembler and dump regexes are brittle: harmless changes in mnemonic choice, operand order, register allocation, or comment formatting can break the test.
- The test is optimization-sensitive, so valid canonicalization or combine changes can alter the expected code shape without a functional bug.
- Masked variants are common regression points for merge-versus-zero behavior, destination preservation, and correct mask-width handling.
- Floating-point corner cases remain important here, especially NaNs, signed zero, infinities, denormals, and immediate-controlled rounding behavior.

## Test/Build Signals
- Mode directive: `dg-do compile`.
- Build options: `dg-options "-O2 -mavx512fp16 -mavx512vl -mavx512dq"`.
- Assembler scan signals: `dg-final { scan-assembler-times "vpxor\[^\n\]*%ymm\[0-9\]+" 3 }`; `dg-final { scan-assembler-times "vmovaps\[ \\t\]+\[^\{\n\]*%ymm\[0-9\]+\{%k\[1-7\]\}(?:\n|\[ \\t\]+#)" 1 }`; `dg-final { scan-assembler-times "vmovaps\[ \\t\]+\[^\{\n\]*%ymm\[0-9\]+\{%k\[1-7\]\}\{z\}(?:\n|\[ \\t\]+#)" 1 }`; `dg-final { scan-assembler-times "vpxor\[^\n\]*%xmm\[0-9\]+" 3 }`; `dg-final { scan-assembler-times "vmovaps\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+\{%k\[1-7\]\}(?:\n|\[ \\t\]+#)" 1 }`; plus 1 more assembler scan(s).
- Compile-mode success requires the source to compile cleanly and satisfy every final scan directive against the generated assembly or dumps.
