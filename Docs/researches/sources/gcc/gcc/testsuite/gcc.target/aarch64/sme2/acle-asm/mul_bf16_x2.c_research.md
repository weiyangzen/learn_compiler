# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/mul_bf16_x2.c

## Purpose
Validates BF16 multi-vector multiply intrinsics and single-lane forms, with special attention to awkward register moves around grouped Z operands.

## Important APIs/Data Structures
Test harness macros: `TEST_XN`, `TEST_XN_SINGLE`, `TEST_XN_SINGLE_AWKWARD`, `TEST_XN_SINGLE_Z15`. ACLE APIs exercised: `svmul_bf16_x2`, `svmul`, `svmul_single_bf16_x2`. Key data types: `svbfloat16x2_t`, `svbfloat16_t`. Assembly shapes under inspection: `bfmul`, `mov`.

## Control Flow
The file is declarative: 17 macro-instantiated wrappers are emitted from `TEST_XN`, `TEST_XN_SINGLE`, `TEST_XN_SINGLE_AWKWARD`, `TEST_XN_SINGLE_Z15` and each wrapper is paired with a regex comment that `check-function-bodies` matches against generated assembly. The wrappers intentionally vary destination aliasing and awkward source registers so the compiler may need temporary moves before issuing the expected grouped-vector instruction. The file-level pragma `+sve-bfscale` requests the feature subset needed for this instruction family.

## Dependencies
Depends on `test_sme2_acle.h` for test macros, typed aliases, and the assembly-check harness used by every wrapper. Also depends on the compiler accepting the file-local target feature pragma `+sve-bfscale`. The explicit runner dependency in the file body is the standard `check-function-bodies` DejaGnu post-pass embedded in the header comment.

## Integration Points
This source plugs into the GCC AArch64 testsuite as an instruction-selection oracle: `svmul_bf16_x2`, `svmul`, `svmul_single_bf16_x2` must lower to `bfmul`, `mov` while still matching the generic overload spellings embedded beside the typed calls.

## Risks
The main failure mode is drift between ACLE intrinsic expansion and the regex patterns in the comments, which can hide backend regressions or produce brittle false failures when register allocation strategy changes. Grouped-vector tests are especially sensitive to temporary move insertion around awkward source/destination registers.

## Test/Build Signals
The file contains 17 wrapper tests; representative names include `mul_z0_z0_z4`, `mul_z0_z4_z0`, `mul_z0_z4_z28`. Expected instructions seen in the regex bodies are `bfmul`, `mov`. Build-time feature enablement comes from `+sve-bfscale`. Successful execution signal is a clean `check-function-bodies` match after compilation or assembly.
