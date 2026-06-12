# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16vl-complex-broadcast-1.c

## Purpose
- This is a compile-only regression test that validates GCC lowering by inspecting emitted code or dumps rather than executing the program.
- It exercises the intrinsic family centered on `_mm256_fcmadd_pch` and related variants through `_mm_set1_pch`.

## Important APIs/Data Structures
- Primary APIs are Intel vector intrinsics from `<immintrin.h>` or helper macros that expand to them: `_mm256_fcmadd_pch`, `_mm256_fmadd_pch`, `_mm256_set1_pch`, `_mm512_fcmadd_pch`, `_mm512_fmadd_pch`, `_mm512_set1_pch`, `_mm_fcmadd_pch`, `_mm_fmadd_pch`, `_mm_set1_pch`.
- Key data structures and types include `__m128h`, `__m256h`, `__m512h`; these encode vector lanes, masks, or helper unions used for exact lane-by-lane comparisons.

## Control Flow
- Named control points are `avx_test`.
- The body is mostly straight-line: construct operands, invoke intrinsics or builtins, and rely on post-compile scans or direct comparisons for validation.

## Dependencies
- Compilation depends on `-O2 -mavx512fp16 -mavx512vl` so the intended ISA subset, optimization pipeline, and any dump generation are active.
- Direct includes are `immintrin.h`.

## Integration Points
- For compile mode, success is determined after compilation by scan directives, so the integration boundary is the produced assembly or dump file.
- The intrinsic calls validate the full path from Intel header declarations through GCC builtin expansion into i386 backend instruction selection.

## Risks
- Assembler and dump regexes are brittle: harmless changes in mnemonic choice, operand order, register allocation, or comment formatting can break the test.
- The test is optimization-sensitive, so valid canonicalization or combine changes can alter the expected code shape without a functional bug.
- Floating-point corner cases remain important here, especially NaNs, signed zero, infinities, denormals, and immediate-controlled rounding behavior.

## Test/Build Signals
- Mode directive: `dg-do compile`.
- Build options: `dg-options "-O2 -mavx512fp16 -mavx512vl"`.
- Compile-mode success requires the source to compile cleanly and satisfy every final scan directive against the generated assembly or dumps.
