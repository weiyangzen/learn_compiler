# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/ashltidisi.c

## Purpose
This runtime regression tests left-shifting 32-bit and 64-bit values into 128-bit results. It checks both unsigned and signed paths and then confirms the backend chooses the expected helper pattern using `asr` rather than `extr`.

## Important APIs/Data Structures
Important elements are the `GEN_TEST_CASE` macro that emits four shift helpers, the `SHIFT_CHECK` macro used in `main`, and the `__int128` / `__uint128_t` types under test. Locally visible functions: `GEN_TEST_CASE`. Key macros: `GEN_TEST_CASE`; `SHIFT_CHECK`.

## Control Flow
`main` invokes each generated helper with several constants and compares the result against a direct C cast-and-shift expression. Any mismatch triggers `abort`, and the file also scans the resulting assembly for three `asr` instructions and no `extr`.

## Dependencies
Dependencies are standard extended integer support plus the AArch64 backend's code generation for TImode shift expansion. The test uses `-save-temps` so the assembler scan has stable output.

## Integration Points
It integrates with both middle-end semantics for wide shifts and target-specific code generation for 128-bit operations on AArch64.

## Risks
The mixed semantic and codegen assertions mean the failure surface is broad. Instruction-selection heuristics could also change while remaining correct, which would trip the scan expectations.

## Test/Build Signals
Execution mode: `/* { dg-do run } */`. Target/options gates: `/* { dg-options "-O2 -save-temps" } */`. Assembler/dump checks: `/* { dg-final { scan-assembler-times "asr" 3 } } */`; `/* { dg-final { scan-assembler-not "extr\t" } } */`.
