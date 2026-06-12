# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/aes-fuse-2.c

## Purpose
This compile-only crypto test checks that the backend fuses XOR-plus-AES patterns into `crypto_aesd_fused` forms instead of leaving separate logical instructions. The source spaces the AES operations with dummy vector additions so the scheduler still has to recognize the fusible windows.

## Important APIs/Data Structures
Important APIs are `<arm_neon.h>`, the local `AESD/AESIMC` helper macros, the constant zero key, and the global vector temporaries `a`..`y`/`k`. The file uses AES intrinsics directly rather than through a harness. Headers/templates referenced: `<arm_neon.h>`. Locally visible functions: `foo`. Key macros: `AESD`; `AESIMC`. Notable builtin/intrinsic calls: `vaesdq_u8`; `vaesimcq_u8`; `vaddq_u8`.

## Control Flow
`foo` performs several AES rounds, interleaves unrelated `vaddq_u8` work, introduces explicit XOR-with-key patterns before `AESE`/`AESD`, and then runs the matching mix-columns stage. The `dg-final` checks inspect the emitted assembly for fused forms and ensure the standalone XOR instruction disappeared.

## Dependencies
Dependencies are the AES extension options in the DejaGnu directives and `<arm_neon.h>`. The `-dp` option is used so the assembler scan can see the backend's annotated instruction selection. DejaGnu target filters make the test architecture-sensitive.

## Integration Points
The test integrates with AArch64 crypto combine/fusion passes rather than semantic correctness checking. It is specifically guarding a backend optimization that rewrites an IR pattern into a target-specific fused crypto operation.

## Risks
Fusion tests are sensitive to scheduling and combine heuristics, so harmless backend refactors can trip the expected counts. The use of global temporaries also means aliasing or optimization changes could alter instruction placement.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-options "-O3 -mcpu=cortex-a72+aes -dp" } */`; `/* { dg-additional-options "-march=armv8-a+aes" { target { aarch64*-*-* } } }*/`. Assembler/dump checks: `/* { dg-final { scan-assembler-times "crypto_aesd_fused" 6 } } */`; `/* { dg-final { scan-assembler-not "veor" } } */`.
