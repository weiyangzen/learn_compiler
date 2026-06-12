# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-vfnmsubXXXph-1a.c

## Purpose
- This is a compile-only regression test that validates GCC lowering by inspecting emitted code or dumps rather than executing the program.
- It exercises the intrinsic family centered on `_mm512_fnmsub_ph` and related variants through `_mm512_maskz_fnmsub_round_ph`.
- Masked merge and/or mask-zero forms are part of the expected coverage.
- The coverage also includes rounding or SAE encodings, so operand decoration and immediate handling matter in addition to plain opcode selection.

## Important APIs/Data Structures
- Primary APIs are Intel vector intrinsics from `<immintrin.h>` or helper macros that expand to them: `_mm512_fnmsub_ph`, `_mm512_fnmsub_round_ph`, `_mm512_mask3_fnmsub_ph`, `_mm512_mask3_fnmsub_round_ph`, `_mm512_mask_fnmsub_ph`, `_mm512_mask_fnmsub_round_ph`, `_mm512_maskz_fnmsub_ph`, `_mm512_maskz_fnmsub_round_ph`.
- Key data structures and types include `__m512h`, `__mmask32`; these encode vector lanes, masks, or helper unions used for exact lane-by-lane comparisons.

## Control Flow
- Named control points are `avx512f_test`.
- The body is mostly straight-line: construct operands, invoke intrinsics or builtins, and rely on post-compile scans or direct comparisons for validation.

## Dependencies
- Compilation depends on `-mavx512fp16 -O2` so the intended ISA subset, optimization pipeline, and any dump generation are active.
- Direct includes are `immintrin.h`.

## Integration Points
- DejaGnu integration includes 8 assembler scan assertion(s), tying source constructs to exact backend mnemonics, masks, or register widths.
- For compile mode, success is determined after compilation by scan directives, so the integration boundary is the produced assembly or dump file.
- The intrinsic calls validate the full path from Intel header declarations through GCC builtin expansion into i386 backend instruction selection.

## Risks
- Assembler and dump regexes are brittle: harmless changes in mnemonic choice, operand order, register allocation, or comment formatting can break the test.
- The test is optimization-sensitive, so valid canonicalization or combine changes can alter the expected code shape without a functional bug.
- Masked variants are common regression points for merge-versus-zero behavior, destination preservation, and correct mask-width handling.

## Test/Build Signals
- Mode directive: `dg-do compile`.
- Build options: `dg-options "-mavx512fp16 -O2"`.
- Assembler scan signals: `dg-final { scan-assembler-times "vfnmsub...ph\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+(?:\n|\[ \\t\]+#)" 1 }`; `dg-final { scan-assembler-times "vfnmsub...ph\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+\{%k\[1-7\]\}(?:\n|\[ \\t\]+#)" 2 }`; `dg-final { scan-assembler-times "vfnmsub231ph\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+\{%k\[1-7\]\}(?:\n|\[ \\t\]+#)" 1 }`; `dg-final { scan-assembler-times "vfnmsub...ph\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+\{%k\[1-7\]\}\{z\}(?:\n|\[ \\t\]+#)" 1 }`; `dg-final { scan-assembler-times "vfnmsub...ph\[ \\t\]+\[^\n\]*\{rn-sae\}\[^\{\n\]*%zmm\[0-9\]+(?:\n|\[ \\t\]+#)" 1 }`; plus 3 more assembler scan(s).
- Compile-mode success requires the source to compile cleanly and satisfy every final scan directive against the generated assembly or dumps.
