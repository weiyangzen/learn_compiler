# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vuzp_half.c

## Purpose
This file tests the split-lane forms of `vuzp` by checking both the `1` and `2` variants separately. Unlike the paired-result tests, it explicitly drives the half-select intrinsics and validates the two result halves against distinct expected vectors.

## Important APIs/Data Structures
Important pieces are `exec_vuzp_half`, the `expected1`/`expected2` tables, and the local `TEST_*1` and `TEST_*2` macro wrappers that map directly onto the half-select intrinsics. Vector data spans integer, unsigned, polynomial, optional MFLOAT8, FP16, and wide FP32/FP64 cases where supported. Headers/templates referenced: `<arm_neon.h>`; `"arm-neon-ref.h"`; `"compute-ref-data.h"`. Locally visible functions: `exec_vuzp_half`; `main`. Key macros: `TEST_MSG`; `TEST_VUZP`; `TEST_VUZP1`; `TEST_VUZP2`.

## Control Flow
`main` calls `exec_vuzp_half`, which initializes source vectors, seeds a second vector with constant patterns, runs all `*1` forms, checks `expected1`, resets shared result storage, runs all `*2` forms, and then checks `expected2`. The file carries the full orchestration locally rather than delegating to a template include.

## Dependencies
Dependencies are `<arm_neon.h>`, `arm-neon-ref.h`, and `compute-ref-data.h`. Some variants are skipped on AArch32, and FP16/MFLOAT8 participation is gated with preprocessor checks. Local integration files named by this source: `arm-neon-ref.h`; `compute-ref-data.h`. DejaGnu target filters make the test architecture-sensitive.

## Integration Points
This test integrates with the shared result buffer and `CHECK*` helpers from the AdvSIMD harness, but its half-selection control flow is authored directly in the file. It therefore serves as both data provider and driver for the half-result intrinsics.

## Risks
Because it manually enumerates every type/width combination, omissions or inconsistent clean/reset behavior can create false failures. The split between `expected1` and `expected2` also makes off-by-one lane mistakes easy to encode in the test itself.

## Test/Build Signals
Target/options gates: `/* { dg-skip-if "" { arm*-*-* } } */`.
