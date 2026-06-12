# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/read_za16_vg1x2.c

## Purpose
Validates direct ZA reads into grouped Z registers through vg1xN addressing forms and element-type overloads.

## Important APIs/Data Structures
Test harness macros: `TEST_READ_ZA_XN`. ACLE APIs exercised: `svread_za16_f16_vg1x2`, `svread_za16_s16_vg1x2`, `svread_za16_u16_vg1x2`, `svread_za16_bf16_vg1x2`. Key data types: `svfloat16x2_t`, `svint16x2_t`, `svuint16x2_t`, `svbfloat16x2_t`. Assembly shapes under inspection: `mov`, `mova`, `add`, `sub`.

## Control Flow
The file is declarative: 12 macro-instantiated wrappers are emitted from `TEST_READ_ZA_XN` and each wrapper is paired with a regex comment that `check-function-bodies` matches against generated assembly. The wrappers vary tile numbers, row/column indices, element-type overloads, grouped destinations, and boundary offsets such as `+7`, `+8`, or `-1` to confirm address folding rules.

## Dependencies
Depends on `test_sme2_acle.h` for test macros, typed aliases, and the assembly-check harness used by every wrapper. The explicit runner dependency in the file body is the standard `check-function-bodies` DejaGnu post-pass embedded in the header comment.

## Integration Points
This source plugs into the GCC AArch64 testsuite as an instruction-selection oracle: `svread_za16_f16_vg1x2`, `svread_za16_s16_vg1x2`, `svread_za16_u16_vg1x2`, `svread_za16_bf16_vg1x2` must lower to `mov`, `mova`, `add`, `sub` while still matching the generic overload spellings embedded beside the typed calls. It also integrates with ZA addressing and grouped-register allocation rules, not just opcode selection.

## Risks
The main failure mode is drift between ACLE intrinsic expansion and the regex patterns in the comments, which can hide backend regressions or produce brittle false failures when register allocation strategy changes. Grouped-vector tests are especially sensitive to temporary move insertion around awkward source/destination registers. ZA read tests also risk boundary bugs in folded index arithmetic, tile-orientation selection, or row/column encoding.

## Test/Build Signals
The file contains 12 wrapper tests; representative names include `read_0_z0`, `read_w0_z0`, `read_w7_z0`. Expected instructions seen in the regex bodies are `mov`, `mova`, `add`, `sub`. Successful execution signal is a clean `check-function-bodies` match after compilation or assembly.
