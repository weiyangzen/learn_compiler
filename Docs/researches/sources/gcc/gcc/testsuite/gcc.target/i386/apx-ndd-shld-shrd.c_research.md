# Research: sources/gcc/gcc/testsuite/gcc.target/i386/apx-ndd-shld-shrd.c

## Purpose
This file is a run-time APX feature testcase covering new x86 instruction forms, constraints, or diagnostics. It verifies success by scanning assembly or dump output for specific backend patterns.

## Important APIs/Data Structures
- Key callable units in the file are `test64r()`, `test64l()`, `test32r()`, `test32l()`, `testu64l()`, `testu64r()`, `testu32l()`, `testu32r()`, which embody the operation sequence the test wants GCC to lower.

## Control Flow
- The testcase uses 1 loop construct(s) to drive repeated operations or select expected/unsupported paths.
- Execution centers on `test64r()`, `test64l()`, `test32r()`, `test32l()`, `testu64l()`, `testu64r()`, with each function isolating one code-generation scenario.
- For non-runtime confirmation, DejaGnu `dg-final` scans act as the final decision point by matching emitted assembly or dump text.

## Dependencies
- The file is mostly self-contained and depends on the DejaGnu directives plus the compiler-provided x86 target environment more than on external headers.
- Build-time dependencies include explicit compiler mode selection via `dg-options "-O2 -Wno-shift-count-overflow -m64 -mapxf" `.

## Integration Points
- The primary integration point is the GCC testsuite harness: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives tell DejaGnu how to build and judge the file.

## Risks
- APX coverage is brittle against assembler syntax changes and evolving instruction spellings; a backend change can fail either because code generation regressed or because the expected textual mnemonic changed.
- Assembly/dump scans may need adjustment when instruction scheduling, alternative canonical mnemonics, or dump formatting changes without breaking correctness.

## Test/Build Signals
- Build flags: `dg-options "-O2 -Wno-shift-count-overflow -m64 -mapxf" `.
- Post-build checks: `scan-assembler-times {(?n)shld[ql]?[\t ]*\$2`; `scan-assembler-times {(?n)shrd[ql]?[\t ]*\$2`.
