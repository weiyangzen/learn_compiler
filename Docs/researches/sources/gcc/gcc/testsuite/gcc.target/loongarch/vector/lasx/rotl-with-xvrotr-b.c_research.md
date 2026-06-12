# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/rotl-with-xvrotr-b.c

## Purpose
This compile-only wrapper verifies that byte-lane rotate-left idioms are recognized and lowered to LASX rotate-right plus negate instructions. It specifically targets the byte form `xvrotr.b`.

## Important APIs/Data Structures
- Defines `VLEN 32` before including `../lsx/rotl-with-vrotr-b.c`.
- Local behavior is entirely expressed through compile options and assembly expectations.

## Control Flow
- The included file provides the actual rotate testcase body.
- `VLEN` selects the 256-bit LASX variant instead of the 128-bit LSX case.
- GCC compiles the shared body and the test inspects the resulting assembly.

## Dependencies
- `../lsx/rotl-with-vrotr-b.c`, not inspected here because it is outside the provided file list.
- `dg-options "-O2 -mlasx -fno-vect-cost-model"`.

## Integration Points
- Reuses a shared rotate idiom testcase across LSX and LASX widths.
- Focuses on peephole/pattern recognition in the LoongArch vector backend.

## Risks
- Meaningful source logic resides in the included file, so local visibility is minimal.
- Assembly-count checks are sensitive to optimizer reshaping and instruction selection changes.

## Test/Build Signals
- `scan-assembler-times "xvrotr\\.b" 2`.
- `scan-assembler-times "xvneg\\.b" 1`.
- Compile-only test.
