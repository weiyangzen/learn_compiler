# Research: sources/gcc/gcc/testsuite/gcc.target/i386/pr101989-broadcast-1.c

## Purpose
This file is a compile-only GCC i386 testcase for `pr101989 broadcast 1`. It is written to make GCC choose a particular x86 lowering, optimization, or attribute handling path and then validates that result through the testsuite harness.

## Important APIs/Data Structures
- Defined functions and test entrypoints: `copysign2_pd`, `mask_pternlog`, `maskz_pternlog`, `none_pternlog`.
- Externally provided or forward-declared call sites: `_mm256_or_pd`, `_mm256_mask_ternarylogic_epi64`, `_mm256_maskz_ternarylogic_epi64`, `_mm256_ternarylogic_epi64`.
- Important builtins or intrinsics: `_mm256_castpd_si256`, `_mm256_castsi256_pd`, `_mm256_slli_epi64`, `_mm256_cmpeq_epi64`, `_mm256_or_pd`, `_mm256_and_pd`, `_mm256_andnot_pd`, `_mm256_mask_ternarylogic_epi64`, `_mm256_set1_epi64x`, `_mm256_maskz_ternarylogic_epi64`, `_mm256_ternarylogic_epi64`.

## Control Flow
- DejaGNU compiles the file with its declared options but does not execute it, so the source is intentionally shaped for backend observability rather than runtime coverage.
- The main control surface is `copysign2_pd`, `mask_pternlog`, `maskz_pternlog`, `none_pternlog`, which encode the operation or attribute combination GCC must lower.
- After compilation, `dg-final` directives scan the assembler or dumps for specific instruction forms, counts, or forbidden fallback sequences.

## Dependencies
- Primary compiler configuration comes from: `"-O2 -mavx512vl"`.
- Conditional target-specific options are layered in with: `"-fno-PIE" { target ia32`.

## Integration Points
- The file plugs into the GCC testsuite through DejaGNU directives that select the target environment, optimization level, and pass/fail mechanism for this exact x86 regression shape.
- Intrinsic and builtin usage ties the testcase directly to GCC's front end to backend lowering path, so failures usually indicate instruction selection or expansion regressions rather than generic C semantics.
- The decisive backend integration signal is the post-build scan for patterns such as `vpternlog`, `\\\{1to4\\\}`.

## Risks
- Assembler and dump regexes are brittle, so harmless mnemonic spelling, operand formatting, or scheduling changes can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGNU mode: `compile`.
- Key `dg-options`: `"-O2 -mavx512vl"`.
- Key `dg-additional-options`: `"-fno-PIE" { target ia32`.
- `dg-final` scans look for or forbid: `vpternlog`, `\\\{1to4\\\}`.
