# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/mls_za64_u16_vg4x1.c

## Purpose
Exercises ZA multiply-subtract intrinsics and their overloaded aliases, including scalar-lane forms, index arithmetic, and awkward register placements.

## Important APIs/Data Structures
Test harness macros: `TEST_ZA_X1`. ACLE APIs exercised: `svmls_za64_u16_vg4x1`, `svmls_za64_vg4x1`. Key data types: `svuint16_t`. Assembly shapes under inspection: `mov`, `umlsll`, `add`, `sub`.

## Control Flow
The file is declarative: 15 macro-instantiated wrappers are emitted from `TEST_ZA_X1` and each wrapper is paired with a regex comment that `check-function-bodies` matches against generated assembly. Coverage spans immediate-zero indices, live W-register indices, positive and negative index arithmetic, grouped-vector operands, and single-vector/lane forms when present. The file-level pragma `+sme-i16i64` requests the feature subset needed for this instruction family.

## Dependencies
Depends on `test_sme2_acle.h` for test macros, typed aliases, and the assembly-check harness used by every wrapper. Also depends on the compiler accepting the file-local target feature pragma `+sme-i16i64`. The explicit runner dependency in the file body is the standard `check-function-bodies` DejaGnu post-pass embedded in the header comment.

## Integration Points
This source plugs into the GCC AArch64 testsuite as an instruction-selection oracle: `svmls_za64_u16_vg4x1`, `svmls_za64_vg4x1` must lower to `mov`, `umlsll`, `add`, `sub` while still matching the generic overload spellings embedded beside the typed calls. It therefore checks both intrinsic front-end naming and backend tile/register encoding paths.

## Risks
The main failure mode is drift between ACLE intrinsic expansion and the regex patterns in the comments, which can hide backend regressions or produce brittle false failures when register allocation strategy changes. Grouped-vector tests are especially sensitive to temporary move insertion around awkward source/destination registers.

## Test/Build Signals
The file contains 15 wrapper tests; representative names include `mls_0_z0_z0`, `mls_w0_z0_z3`, `mls_w7_z0_z3`. Expected instructions seen in the regex bodies are `mov`, `umlsll`, `add`, `sub`. Build-time feature enablement comes from `+sme-i16i64`. Successful execution signal is a clean `check-function-bodies` match after compilation or assembly.
