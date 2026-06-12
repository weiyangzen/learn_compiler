# Research: sources/gcc/gcc/testsuite/gcc.target/i386/apx-legacy-insn-check-norex2.c

## Purpose
This file is a run-time APX feature testcase covering new x86 instruction forms, constraints, or diagnostics. It verifies success by scanning assembly or dump output for specific backend patterns.

## Important APIs/Data Structures
- The central APIs are the target intrinsics `__asm__`, `__attribute__`, `_fxrstor64`, `_fxsave64`, `_mm256_blend_epi16`, `_mm256_blend_pd`, `_mm256_blend_ps`, `_mm256_blendv_epi8`, `_mm256_blendv_pd`, `_mm256_blendv_ps`, and additional target intrinsics, which are the direct surface being validated.
- Key callable units in the file are `__attribute__()`, which embody the operation sequence the test wants GCC to lower.
- Macros such as `DTYPE32`, `DTYPE` parameterize repeated cases or rename the test entrypoint for shared harness code.

## Control Flow
- The testcase uses 1 loop construct(s) to drive repeated operations or select expected/unsupported paths.
- Execution centers on `__attribute__()`, with each function isolating one code-generation scenario.
- For non-runtime confirmation, DejaGnu `dg-final` scans act as the final decision point by matching emitted assembly or dump text.

## Dependencies
- Direct source dependencies are `immintrin.h` (Intel SIMD/AMX intrinsic declarations).
- Build-time dependencies include explicit compiler mode selection via `dg-options "-O3 -mapxf -m64 -DDTYPE32" `.

## Integration Points
- The primary integration point is the GCC testsuite harness: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives tell DejaGnu how to build and judge the file.
- It also integrates with GCC’s x86 builtin/intrinsic mapping layer, because the source-level intrinsic calls must lower to the instruction family named by the testcase.
- Function attributes in the source intentionally couple the testcase to backend decisions such as inlining, interrupt handling, register preservation, or optimization level.

## Risks
- APX coverage is brittle against assembler syntax changes and evolving instruction spellings; a backend change can fail either because code generation regressed or because the expected textual mnemonic changed.
- Assembly/dump scans may need adjustment when instruction scheduling, alternative canonical mnemonics, or dump formatting changes without breaking correctness.

## Test/Build Signals
- Build flags: `dg-options "-O3 -mapxf -m64 -DDTYPE32" `.
- Post-build checks: `scan-assembler-not "xsave64\[ \\t]+\\\.\\\*r\(1\[6-9\]\|2\[0-9\]|30\|31\)"`; `scan-assembler-not "xrstor64\[ \\t]+\\\.\\\*r\(1\[6-9\]\|2\[0-9\]|30\|31\)"`; `scan-assembler-not "fxsave64\[ \\t]+\\\.\\\*r\(1\[6-9\]\|2\[0-9\]|30\|31\)"`; `scan-assembler-not "fxrstor64\[ \\t]+\\\.\\\*r\(1\[6-9\]\|2\[0-9\]|30\|31\)"`; `scan-assembler-not "v?pcmpeqq\[ \\t]+\\\.\\\*r\(1\[6-9\]\|2\[0-9\]|30\|31\)"`; `scan-assembler-not "v?pcmpgtq\[ \\t]+\\\.\\\*r\(1\[6-9\]\|2\[0-9\]|30\|31\)"`.
