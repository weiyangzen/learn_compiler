# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16vl-vcmpph-1a.c

## Purpose
- This is a compile-only regression test that validates GCC lowering by inspecting emitted code or dumps rather than executing the program.
- It exercises the intrinsic family centered on `_mm256_cmp_ph_mask` and related variants through `_mm_mask_cmp_ph_mask`.
- Masked merge and/or mask-zero forms are part of the expected coverage.

## Important APIs/Data Structures
- Primary APIs are Intel vector intrinsics from `<immintrin.h>` or helper macros that expand to them: `_mm256_cmp_ph_mask`, `_mm256_mask_cmp_ph_mask`, `_mm_cmp_ph_mask`, `_mm_mask_cmp_ph_mask`.
- Key data structures and types include `__m128h`, `__m256h`, `__mmask16`, `__mmask8`; these encode vector lanes, masks, or helper unions used for exact lane-by-lane comparisons.

## Control Flow
- Named control points are `avx512f_test`.
- The body is mostly straight-line: construct operands, invoke intrinsics or builtins, and rely on post-compile scans or direct comparisons for validation.

## Dependencies
- Compilation depends on `-mavx512fp16 -mavx512vl -O2` so the intended ISA subset, optimization pipeline, and any dump generation are active.
- Direct includes are `immintrin.h`.

## Integration Points
- DejaGnu integration includes 4 assembler scan assertion(s), tying source constructs to exact backend mnemonics, masks, or register widths.
- For compile mode, success is determined after compilation by scan directives, so the integration boundary is the produced assembly or dump file.
- The intrinsic calls validate the full path from Intel header declarations through GCC builtin expansion into i386 backend instruction selection.

## Risks
- Assembler and dump regexes are brittle: harmless changes in mnemonic choice, operand order, register allocation, or comment formatting can break the test.
- The test is optimization-sensitive, so valid canonicalization or combine changes can alter the expected code shape without a functional bug.
- Masked variants are common regression points for merge-versus-zero behavior, destination preservation, and correct mask-width handling.

## Test/Build Signals
- Mode directive: `dg-do compile`.
- Build options: `dg-options "-mavx512fp16 -mavx512vl -O2"`.
- Assembler scan signals: `dg-final { scan-assembler-times "vcmpph\[ \\t\]+\\\$1\[^\n\r]*%ymm\[0-9\]+\[^\n\r]*%ymm\[0-9\]+\[^\n\r]*%k\[0-9\](?:\n|\[ \\t\]+#)" 1 }`; `dg-final { scan-assembler-times "vcmpph\[ \\t\]+\\\$2\[^\n\r]*%ymm\[0-9\]+\[^\n\r]*%ymm\[0-9\]+\[^\n\r]*%k\[0-9\]\{%k\[0-9\]\}\[^\n\r]*(?:\n|\[ \\t\]+#)" 1 }`; `dg-final { scan-assembler-times "vcmpph\[ \\t\]+\\\$3\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%k\[0-9\](?:\n|\[ \\t\]+#)" 1 }`; `dg-final { scan-assembler-times "vcmpph\[ \\t\]+\\\$4\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%k\[0-9\]\{%k\[0-9\]\}\[^\n\r]*(?:\n|\[ \\t\]+#)" 1 }`.
- Compile-mode success requires the source to compile cleanly and satisfy every final scan directive against the generated assembly or dumps.
