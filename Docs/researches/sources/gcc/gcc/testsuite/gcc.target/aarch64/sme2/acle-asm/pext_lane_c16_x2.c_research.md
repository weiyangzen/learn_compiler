# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/pext_lane_c16_x2.c

## Purpose
Validates predicate-lane extraction intrinsics from PN registers into ordinary predicate results for the file-specific element width/grouping.

## Important APIs/Data Structures
Test harness macros: `TEST_EXTRACT_PN`. ACLE APIs exercised: `svpext_lane_c16_x2`. Key data types: `svboolx2_t`. Assembly shapes under inspection: `mov`, `pext`.

## Control Flow
The file is declarative: 5 macro-instantiated wrappers are emitted from `TEST_EXTRACT_PN` and each wrapper is paired with a regex comment that `check-function-bodies` matches against generated assembly. Each wrapper extracts a fixed lane from a PN register; when the destination is not already in the right architectural class, the expected pattern includes a `mov` bridge.

## Dependencies
Depends on `test_sme2_acle.h` for test macros, typed aliases, and the assembly-check harness used by every wrapper. The explicit runner dependency in the file body is the standard `check-function-bodies` DejaGnu post-pass embedded in the header comment.

## Integration Points
This source plugs into the GCC AArch64 testsuite as an instruction-selection oracle: `svpext_lane_c16_x2` must lower to `mov`, `pext` while still matching the generic overload spellings embedded beside the typed calls. Its main integration surface is compact predicate register-class handling between ACLE names and architectural PN/P registers.

## Risks
The main failure mode is drift between ACLE intrinsic expansion and the regex patterns in the comments, which can hide backend regressions or produce brittle false failures when register allocation strategy changes. Grouped-vector tests are especially sensitive to temporary move insertion around awkward source/destination registers. Predicate tests are small but can regress if compact predicate register naming or move bridging rules change.

## Test/Build Signals
The file contains 5 wrapper tests; representative names include `pext_lane_p2_pn0_0`, `pext_lane_p5_pn7_1`, `pext_lane_p9_pn8_0`. Expected instructions seen in the regex bodies are `mov`, `pext`. Successful execution signal is a clean `check-function-bodies` match after compilation or assembly.
