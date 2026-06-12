# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/qcvtn_u16_s64_x4.c

## Purpose
Validates saturating narrowing conversion intrinsics that use the `*n` opcode family for the file-specific signedness pairing.

## Important APIs/Data Structures
Test harness macros: `TEST_X4_NARROW`. ACLE APIs exercised: `svqcvtn_u16_s64_x4`, `svqcvtn_u16`. Key data types: `svint64x4_t`, `svuint16_t`. Assembly shapes under inspection: `sqcvtun`, `mov`.

## Control Flow
The file is declarative: 6 macro-instantiated wrappers are emitted from `TEST_X4_NARROW` and each wrapper is paired with a regex comment that `check-function-bodies` matches against generated assembly. The wrappers vary source tuple alignment, destination register, and immediate shifts or narrowing widths so the compiler must pick the right conversion/shift opcode and insert moves for awkward tuples.

## Dependencies
Depends on `test_sme2_acle.h` for test macros, typed aliases, and the assembly-check harness used by every wrapper. The explicit runner dependency in the file body is the standard `check-function-bodies` DejaGnu post-pass embedded in the header comment.

## Integration Points
This source plugs into the GCC AArch64 testsuite as an instruction-selection oracle: `svqcvtn_u16_s64_x4`, `svqcvtn_u16` must lower to `sqcvtun`, `mov` while still matching the generic overload spellings embedded beside the typed calls.

## Risks
The main failure mode is drift between ACLE intrinsic expansion and the regex patterns in the comments, which can hide backend regressions or produce brittle false failures when register allocation strategy changes. Grouped-vector tests are especially sensitive to temporary move insertion around awkward source/destination registers.

## Test/Build Signals
The file contains 6 wrapper tests; representative names include `qcvtn_z0_z0`, `qcvtn_z0_z4`, `qcvtn_z0_z21`. Expected instructions seen in the regex bodies are `sqcvtun`, `mov`. Successful execution signal is a clean `check-function-bodies` match after compilation or assembly.
