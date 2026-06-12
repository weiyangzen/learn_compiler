# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/mls_za32_u8_vg4x2.c

## Purpose
Exercises ZA multiply-subtract intrinsics and their overloaded aliases, including scalar-lane forms, index arithmetic, and awkward register placements.

## Important APIs/Data Structures
Test harness macros: `TEST_ZA_XN`, `TEST_ZA_SINGLE`, `TEST_ZA_SINGLE_Z15`. ACLE APIs exercised: `svmls_za32_u8_vg4x2`, `svmls_za32_vg4x2`, `svmls_single_za32_u8_vg4x2`. Key data types: `svuint8x2_t`, `svuint8_t`. Assembly shapes under inspection: `mov`, `umlsll`, `add`, `sub`, `str`, `ldr`.

## Control Flow
The file is declarative: 25 macro-instantiated wrappers are emitted from `TEST_ZA_XN`, `TEST_ZA_SINGLE`, `TEST_ZA_SINGLE_Z15` and each wrapper is paired with a regex comment that `check-function-bodies` matches against generated assembly. Coverage spans immediate-zero indices, live W-register indices, positive and negative index arithmetic, grouped-vector operands, and single-vector/lane forms when present.

## Dependencies
Depends on `test_sme2_acle.h` for test macros, typed aliases, and the assembly-check harness used by every wrapper. The explicit runner dependency in the file body is the standard `check-function-bodies` DejaGnu post-pass embedded in the header comment.

## Integration Points
This source plugs into the GCC AArch64 testsuite as an instruction-selection oracle: `svmls_za32_u8_vg4x2`, `svmls_za32_vg4x2`, `svmls_single_za32_u8_vg4x2` must lower to `mov`, `umlsll`, `add`, `sub` while still matching the generic overload spellings embedded beside the typed calls. It therefore checks both intrinsic front-end naming and backend tile/register encoding paths.

## Risks
The main failure mode is drift between ACLE intrinsic expansion and the regex patterns in the comments, which can hide backend regressions or produce brittle false failures when register allocation strategy changes. Grouped-vector tests are especially sensitive to temporary move insertion around awkward source/destination registers.

## Test/Build Signals
The file contains 25 wrapper tests; representative names include `mls_0_z0_z0`, `mls_w0_z0_z0`, `mls_w8_z0_z4`. Expected instructions seen in the regex bodies are `mov`, `umlsll`, `add`, `sub`, `str`, `ldr`. Successful execution signal is a clean `check-function-bodies` match after compilation or assembly.
