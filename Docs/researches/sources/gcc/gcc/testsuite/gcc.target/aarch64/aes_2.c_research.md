# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/aes_2.c

## Purpose
This file is a focused AArch64 AES code-generation regression. It verifies that AES intrinsics lower to the expected instructions and, in the combine variants, that the backend avoids unnecessary moves or explicit XOR instructions around AES operations.

## Important APIs/Data Structures
`vaeseq_u8`; `vaesdq_u8` Headers/templates referenced: `"arm_neon.h"`. Locally visible functions: `test0`; `test1`; `test2`; `test3`; `test4`; `test5`; `test6`; `test7`. Notable builtin/intrinsic calls: `vaeseq_u8`; `vaesdq_u8`.

## Control Flow
The local functions (`test0`; `test1`; `test2`; `test3`; `test4`; `test5`; `test6`; `test7`) build small intrinsic expressions and return the result directly. DejaGnu then inspects the generated assembly for the presence or absence of exact AES-related instructions.

## Dependencies
Dependencies are `<arm_neon.h>`/`arm_neon.h` and the AES-related `-march`/`-mcpu` options embedded in the source directives. There is no runtime harness; the test passes purely through compilation and assembly scanning. Local integration files named by this source: `arm_neon.h`.

## Integration Points
The integration target is the ACLE intrinsic expander plus later backend combines that remove redundant moves or merge XOR into AES instruction forms. These tests are narrow but important for crypto code quality.

## Risks
The tests are intentionally instruction-specific, so backend renaming, alternative instruction selection, or small scheduling changes can cause failures. `aes_xor_combine.c` is especially brittle because it encodes a negative expectation for `eor` and `mov`.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-options "-O3 -march=armv8-a+aes" } */`. Assembler/dump checks: `/* { dg-final { scan-assembler-not "mov" } } */`; `/* { dg-final { scan-assembler "aesd\tv" } } */`; `/* { dg-final { scan-assembler "aese\tv" } } */`.
