# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/qdmulh_s64_x4.c

## Purpose
Validates saturating doubling multiply-high intrinsics over grouped vectors, including scalar-lane forms and awkward register shuffles.

## Important APIs/Data Structures
Test harness macros: `TEST_XN`, `TEST_XN_SINGLE`, `TEST_XN_SINGLE_AWKWARD`, `TEST_XN_SINGLE_Z15`. ACLE APIs exercised: `svqdmulh_s64_x4`, `svqdmulh`, `svqdmulh_single_s64_x4`. Key data types: `svint64x4_t`, `svint64_t`. Assembly shapes under inspection: `sqdmulh`, `mov`.

## Control Flow
The file is declarative: 17 macro-instantiated wrappers are emitted from `TEST_XN`, `TEST_XN_SINGLE`, `TEST_XN_SINGLE_AWKWARD`, `TEST_XN_SINGLE_Z15` and each wrapper is paired with a regex comment that `check-function-bodies` matches against generated assembly. The wrappers intentionally vary destination aliasing and awkward source registers so the compiler may need temporary moves before issuing the expected grouped-vector instruction.

## Dependencies
Depends on `test_sme2_acle.h` for test macros, typed aliases, and the assembly-check harness used by every wrapper. The explicit runner dependency in the file body is the standard `check-function-bodies` DejaGnu post-pass embedded in the header comment.

## Integration Points
This source plugs into the GCC AArch64 testsuite as an instruction-selection oracle: `svqdmulh_s64_x4`, `svqdmulh`, `svqdmulh_single_s64_x4` must lower to `sqdmulh`, `mov` while still matching the generic overload spellings embedded beside the typed calls.

## Risks
The main failure mode is drift between ACLE intrinsic expansion and the regex patterns in the comments, which can hide backend regressions or produce brittle false failures when register allocation strategy changes. Grouped-vector tests are especially sensitive to temporary move insertion around awkward source/destination registers.

## Test/Build Signals
The file contains 17 wrapper tests; representative names include `qdmulh_z0_z0_z4`, `qdmulh_z0_z4_z0`, `qdmulh_z0_z4_z28`. Expected instructions seen in the regex bodies are `sqdmulh`, `mov`. Successful execution signal is a clean `check-function-bodies` match after compilation or assembly.
