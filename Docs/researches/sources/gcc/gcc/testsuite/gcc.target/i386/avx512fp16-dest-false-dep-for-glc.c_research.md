# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-dest-false-dep-for-glc.c

## Purpose
Compile-only opcode selection test around _mm512_fmul_pch, _mm512_fmul_round_pch, _mm512_mask_fmul_pch. It gives GCC a narrow intrinsic or expression pattern and then inspects the generated assembly to ensure the AVX512-FP16 backend emits the intended instruction forms, masks, and rounding decorations.

## Important APIs/Data Structures
Primary x86 APIs are `_mm512_fmul_pch`, `_mm512_fmul_round_pch`, `_mm512_mask_fmul_pch`, `_mm512_mask_fmul_round_pch`, `_mm512_maskz_fmul_pch`, `_mm512_maskz_fmul_round_pch`, `_mm_fmul_sch`, `_mm_fmul_round_sch`, `_mm_mask_fmul_sch`, `_mm_mask_fmul_round_sch`, plus related masked/rounded variants. Entry points and helpers are `foo1`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`, `bar1`, `bar2`, `bar3`, `bar4`, with more generated variants following the same scheme.

## Control Flow
Control flow is intentionally trivial. The functions are mostly straight-line wrappers that call one intrinsic variant each so assembler scanning can attribute the emitted instruction form to a single source construct without optimization noise.

## Dependencies
Direct headers: `<immintrin.h>`. It depends on x86 intrinsic declarations for AVX512-FP16 vector and mask types.

## Integration Points
The test is integrated into the GCC testsuite through `dg-do`, `dg-options`, and `dg-final` directives, so its primary consumer is DejaGnu rather than production code. At the compiler boundary, the source integrates frontend intrinsic declarations with backend pattern matching: changing builtin signatures, mask conventions, or opcode selection rules would change this test’s outcome.

## Risks
Assembler regexes are sensitive to backend spelling, instruction aliases, and optimization reshaping. Legitimate codegen refactors can break the test even when semantics remain correct. Masked forms are prone to false positives if merge-vs-zero semantics or inactive-lane preservation are misunderstood; those distinctions are exactly what these tests are guarding.

## Test/Build Signals
Directive summary: `/* { dg-do compile } */` `/* { dg-options "-mavx512fp16 -mavx512vl -mtune=generic -mtune-ctrl=dest_false_dep_for_glc -O2" } */` `/* { dg-final { scan-assembler-times "vxorps" 10 } } */` `/* { dg-final { scan-assembler-times "vfmulcph" 6 } } */` `/* { dg-final { scan-assembler-times "vfmulcsh" 6 } } */` `/* { dg-final { scan-assembler-times "vgetmantsh" 3 } } */` Primary build/test signals come from `/* { dg-final { scan-assembler-times "vxorps" 10 } } */`; `/* { dg-final { scan-assembler-times "vfmulcph" 6 } } */`; `/* { dg-final { scan-assembler-times "vfmulcsh" 6 } } */`; `/* { dg-final { scan-assembler-times "vgetmantsh" 3 } } */`. A passing compile/assemble means both successful code generation and satisfaction of the assembler or dump-file regex checks.
