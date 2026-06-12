# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-broadcast-pr87767-2.c

## Purpose
PR target/87767. Within the GCC i386 testsuite, this file is a runtime regression for `avx512f broadcast pr87767 2` on AVX-512F code generation or execution.

## Important APIs/Data Structures
- Helper macros or macro-driven APIs: `RTEST`, `VTYPE`.

## Control Flow
- The file sets up deterministic inputs in ordinary C data structures before exercising the target operation.
- The final phase compares computed and expected values through helper checkers or direct predicates, then calls `abort` on any mismatch.

## Dependencies
- Direct includes: `"avx512f-helper.h"`, `"avx512f-broadcast-pr87767-1.c"`.
- Compiler configuration depends on: `"-O2 -mavx512f -mavx512dq"`.
- Target gating relies on DejaGNU effective-target checks: `avx512dq`.
- Including `avx512f-helper.h` means the test inherits union wrappers, mask merge/zero helpers, and width-sensitive intrinsic naming macros.
- Execution mode is declared through `run`.

## Integration Points
- The file integrates with the GCC testsuite through DejaGNU directives, target feature selection, and either the shared AVX-512 runtime harness or assembler-scan checks.
- Compile-time customization is routed through local defines such as `AVX512DQ`, `RTEST`.

## Risks
- The testcase is intentionally narrow, so it may miss neighboring regressions that use different vector widths, immediates, masking modes, or optimization levels.

## Test/Build Signals
- DejaGNU mode: `run`.
- Key compile flags: `"-O2 -mavx512f -mavx512dq"`.
- Effective-target requirements: `avx512dq`.
