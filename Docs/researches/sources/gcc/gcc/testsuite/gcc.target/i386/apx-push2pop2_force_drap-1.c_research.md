# Research: sources/gcc/gcc/testsuite/gcc.target/i386/apx-push2pop2_force_drap-1.c

## Purpose
This file is a run-time APX feature testcase covering new x86 instruction forms, constraints, or diagnostics. It verifies success by scanning assembly or dump output for specific backend patterns.

## Important APIs/Data Structures
- The file has no rich C-side API surface; the substantive interface is the embedded assembly pattern or instruction family `or`, `push2`, `pop2`.

## Control Flow
- The testcase uses 1 loop construct(s) to drive repeated operations or select expected/unsupported paths.
- For non-runtime confirmation, DejaGnu `dg-final` scans act as the final decision point by matching emitted assembly or dump text.

## Dependencies
- Direct source dependencies are `apx-push2pop2-1.c`.
- Build-time dependencies include explicit compiler mode selection via `dg-options "-O2 -mapx-features=push2pop2 -fomit-frame-pointer -mforce-drap" `.

## Integration Points
- The primary integration point is the GCC testsuite harness: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives tell DejaGnu how to build and judge the file.

## Risks
- APX coverage is brittle against assembler syntax changes and evolving instruction spellings; a backend change can fail either because code generation regressed or because the expected textual mnemonic changed.
- Assembly/dump scans may need adjustment when instruction scheduling, alternative canonical mnemonics, or dump formatting changes without breaking correctness.

## Test/Build Signals
- Build flags: `dg-options "-O2 -mapx-features=push2pop2 -fomit-frame-pointer -mforce-drap" `.
- Post-build checks: `scan-assembler-times ".cfi_def_cfa_offset 16" 2`; `scan-assembler-times "pushq\[^\n\r]*%r15(?:\n|\[ \\t\]+#)" 1`; `scan-assembler-times ".cfi_offset 15, -16(?:\n|\[ \\t\]+#)" 1`; `scan-assembler-times "push2\[\\t \]*\[^\n\r]*%r13\[^\n\r]*%r14\[^\n\r]*(?:\n|\[ \\t\]+#)" 1`; `scan-assembler-times ".cfi_def_cfa_offset 32" 2`; `scan-assembler-times ".cfi_offset 14, -24(?:\n|\[ \\t\]+#)" 1`.
