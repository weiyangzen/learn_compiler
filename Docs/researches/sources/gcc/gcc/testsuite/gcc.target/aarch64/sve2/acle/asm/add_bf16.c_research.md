# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/add_bf16.c

Observed source facts: functions/macros include `add_bf16_m_tied1, add_bf16_m_tied2, add_bf16_m_untied, add_h4_bf16_m_tied1, add_h4_bf16_m_untied, add_1_bf16_m, add_0p5_bf16_m, add_m1_bf16_m` and `no macros`. Target/build context: #pragma GCC target "+sve-b16b16"; #pragma GCC target "+sme2".

## Purpose
This ACLE assembly test checks bfloat16 `svadd*` intrinsic lowering to `bfadd` forms across merge/zero/agnostic variants, scalar immediates, and target-feature gating. The filename variant `bf16` encodes the signedness/element-width specialization being covered.

## Important APIs/Data Structures
The file includes `test_sve_acle.h` and is driven almost entirely by macro-generated functions such as TEST_UNIFORM_Z, TEST_UNIFORM_Z, TEST_UNIFORM_Z, TEST_UNIFORM_ZD. Those helpers synthesize ACLE wrapper functions around intrinsics like `svadd_bf16` or the overloaded `sv*` forms, often in tied, untied, scalar-immediate, and predicate-policy variants. The expected backend mnemonics visible in this file include bfadd, mov, movprfx, fmov, (.

## Control Flow
These files are declarative rather than algorithmic. Each comment block specifies the exact assembly regex for one helper function, and the following TEST macro instantiates that helper with the corresponding intrinsic call. The tests then rely on `check-function-bodies` to compare the compiled output against those regexes instead of executing code.

## Dependencies
The file depends on the ACLE test harness header `test_sve_acle.h`, GCC AArch64 SVE/SVE2 intrinsic support, and any target pragmas or dejagnu guards present in the source. Some variants also depend on feature gates such as `+sve-b16b16`, `+sve2p1`, or SME compatibility exclusions.

## Integration Points
These tests connect the user-facing ACLE intrinsic API to GCC builtin expansion, operand-tying decisions, register allocation, and final AArch64 instruction selection. The tied/untied cases are specifically aimed at `movprfx`, copy insertion, scalar lane materialization, and predicate-mode lowering.

## Risks
Because the oracle is an assembly regex, the test is sensitive to register-allocation strategy and legitimate alternative encodings. Real regressions include selecting the wrong mnemonic, dropping required `movprfx` setup, mishandling scalar immediates or lane moves, or requiring unavailable target features. Files with xfail comments also document known allocator-sensitive weak spots that can mask backend churn.

## Test/Build Signals

