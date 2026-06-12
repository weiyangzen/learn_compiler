# Research: sources/gcc/gcc/testsuite/gcc.target/i386/apx-ndd.c

## Purpose
This file is a run-time APX feature testcase covering new x86 instruction forms, constraints, or diagnostics. It verifies success by scanning assembly or dump output for specific backend patterns.

## Important APIs/Data Structures
- The central APIs are the target intrinsics `__attribute__`, which are the direct surface being validated.
- Macros such as `FOO`, `FOO1`, `FOO2`, `FOO3`, `FOO4`, `F`, `F1` parameterize repeated cases or rename the test entrypoint for shared harness code.

## Control Flow
- The testcase uses 1 loop construct(s) to drive repeated operations or select expected/unsupported paths.
- For non-runtime confirmation, DejaGnu `dg-final` scans act as the final decision point by matching emitted assembly or dump text.

## Dependencies
- Direct source dependencies are `stdint.h` (fixed-width integer types used in instruction-width-specific checks).
- Build-time dependencies include explicit compiler mode selection via `dg-options "-mapx-features=egpr,push2pop2,ndd,ppx -march=x86-64 -O2" `.

## Integration Points
- The primary integration point is the GCC testsuite harness: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives tell DejaGnu how to build and judge the file.
- It also integrates with GCC’s x86 builtin/intrinsic mapping layer, because the source-level intrinsic calls must lower to the instruction family named by the testcase.
- Function attributes in the source intentionally couple the testcase to backend decisions such as inlining, interrupt handling, register preservation, or optimization level.

## Risks
- APX coverage is brittle against assembler syntax changes and evolving instruction spellings; a backend change can fail either because code generation regressed or because the expected textual mnemonic changed.
- Assembly/dump scans may need adjustment when instruction scheduling, alternative canonical mnemonics, or dump formatting changes without breaking correctness.

## Test/Build Signals
- Build flags: `dg-options "-mapx-features=egpr,push2pop2,ndd,ppx -march=x86-64 -O2" `.
- Post-build checks: `scan-assembler-not "movl"`; `scan-assembler-times "add(?:b|l|w|q)\[^\n\r]*1, \\(%(?:r|e)di\\), %(?:|r|e)a(?:x|l)" 4`; `scan-assembler-times "lea(?:l|q)\[^\n\r]\\(%r(?:d|s)i,%r(?:d|s)i\\), %(?:|r|e)ax" 4`; `scan-assembler-times "add(?:b|l|w|q)\[^\n\r]%(?:|r|e)si(?:|l), \\(%(?:r|e)di\\), %(?:|r|e)a(?:x|l)" 4`; `scan-assembler-times "sub(?:b|l|w|q)\[^\n\r]*1, \\(%(?:r|e)di\\), %(?:|r|e)a(?:x|l)" 4`; `scan-assembler-times "sub(?:b|l|w|q)\[^\n\r]%(?:|r|e)si(?:|l), %(?:|r|e)di, %(?:|r|e)a(?:x|l)" 4`.
