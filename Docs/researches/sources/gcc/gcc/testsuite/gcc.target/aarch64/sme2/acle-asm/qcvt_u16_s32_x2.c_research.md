# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/qcvt_u16_s32_x2.c

## Purpose
Validates saturating narrowing conversion intrinsics from wider source tuples into a smaller destination vector.

## Important APIs/Data Structures
Test harness macros: `TEST_X2_NARROW`. ACLE APIs exercised: `svqcvt_u16_s32_x2`, `svqcvt_u16`. Key data types: `svint32x2_t`, `svuint16_t`. Assembly shapes under inspection: `sqcvtu`, `mov`.

## Control Flow
The file is declarative: 5 macro-instantiated wrappers are emitted from `TEST_X2_NARROW` and each wrapper is paired with a regex comment that `check-function-bodies` matches against generated assembly. The wrappers vary source tuple alignment, destination register, and immediate shifts or narrowing widths so the compiler must pick the right conversion/shift opcode and insert moves for awkward tuples.

## Dependencies
Depends on `test_sme2_acle.h` for test macros, typed aliases, and the assembly-check harness used by every wrapper. The explicit runner dependency in the file body is the standard `check-function-bodies` DejaGnu post-pass embedded in the header comment.

## Integration Points
This source plugs into the GCC AArch64 testsuite as an instruction-selection oracle: `svqcvt_u16_s32_x2`, `svqcvt_u16` must lower to `sqcvtu`, `mov` while still matching the generic overload spellings embedded beside the typed calls.

## Risks
The main failure mode is drift between ACLE intrinsic expansion and the regex patterns in the comments, which can hide backend regressions or produce brittle false failures when register allocation strategy changes. Grouped-vector tests are especially sensitive to temporary move insertion around awkward source/destination registers.

## Test/Build Signals
The file contains 5 wrapper tests; representative names include `qcvt_z0_z0`, `qcvt_z0_z6`, `qcvt_z0_z29`. Expected instructions seen in the regex bodies are `sqcvtu`, `mov`. Successful execution signal is a clean `check-function-bodies` match after compilation or assembly.
