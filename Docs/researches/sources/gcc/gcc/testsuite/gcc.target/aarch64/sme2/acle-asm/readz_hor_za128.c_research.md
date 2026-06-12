# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/readz_hor_za128.c

## Purpose
Validates zeroing horizontal ZA reads that use SME2.1 `movaz` semantics when a source slice is read into a Z register.

## Important APIs/Data Structures
Test harness macros: `TEST_READ_ZA`. ACLE APIs exercised: `svreadz_hor_za128_s8`, `svreadz_hor_za128_u8`, `svreadz_hor_za128_mf8`, `svreadz_hor_za128_s16`, `svreadz_hor_za128_u16`, `svreadz_hor_za128_f16`, `svreadz_hor_za128_bf16`, `svreadz_hor_za128_s32`. Key data types: `svint8_t`, `svuint8_t`, `svmfloat8_t`, `svint16_t`, `svuint16_t`, `svfloat16_t`, `svbfloat16_t`, `svint32_t`. Assembly shapes under inspection: `mov`, `movaz`, `add`, `sub`.

## Control Flow
The file is declarative: 19 macro-instantiated wrappers are emitted from `TEST_READ_ZA` and each wrapper is paired with a regex comment that `check-function-bodies` matches against generated assembly. The wrappers vary tile numbers, row/column indices, element-type overloads, grouped destinations, and boundary offsets such as `+7`, `+8`, or `-1` to confirm address folding rules. The file-level pragma `+sme2p1` requests the feature subset needed for this instruction family.

## Dependencies
Depends on `test_sme2_acle.h` for test macros, typed aliases, and the assembly-check harness used by every wrapper. Also depends on the compiler accepting the file-local target feature pragma `+sme2p1`. The explicit runner dependency in the file body is the standard `check-function-bodies` DejaGnu post-pass embedded in the header comment.

## Integration Points
This source plugs into the GCC AArch64 testsuite as an instruction-selection oracle: `svreadz_hor_za128_s8`, `svreadz_hor_za128_u8`, `svreadz_hor_za128_mf8`, `svreadz_hor_za128_s16` must lower to `mov`, `movaz`, `add`, `sub` while still matching the generic overload spellings embedded beside the typed calls. It also integrates with ZA addressing and grouped-register allocation rules, not just opcode selection.

## Risks
The main failure mode is drift between ACLE intrinsic expansion and the regex patterns in the comments, which can hide backend regressions or produce brittle false failures when register allocation strategy changes. ZA read tests also risk boundary bugs in folded index arithmetic, tile-orientation selection, or row/column encoding.

## Test/Build Signals
The file contains 19 wrapper tests; representative names include `readz_za128_s8_0_0`, `readz_za128_s8_0_1`, `readz_za128_s8_0_w0`. Expected instructions seen in the regex bodies are `mov`, `movaz`, `add`, `sub`. Build-time feature enablement comes from `+sme2p1`. Successful execution signal is a clean `check-function-bodies` match after compilation or assembly.
