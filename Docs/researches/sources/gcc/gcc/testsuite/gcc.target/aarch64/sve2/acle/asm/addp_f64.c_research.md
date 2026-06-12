# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/addp_f64.c

Observed source facts: functions/macros include `addp_f64_m_tied1, addp_f64_m_tied2, addp_f64_m_untied, addp_f64_x_tied1, addp_f64_x_tied2, addp_f64_x_untied, ptrue_addp_f64_x_tied1, ptrue_addp_f64_x_tied2` and `no macros`. Target/build context: no explicit dejagnu metadata detected.

## Purpose
This ACLE assembly test checks that the `addp_f64` intrinsics lower to the expected SVE/SVE2 instruction forms and register-move scaffolding. The filename variant `f64` encodes the signedness/element-width specialization being covered.

## Important APIs/Data Structures
The file includes `test_sve_acle.h` and is driven almost entirely by macro-generated functions such as TEST_UNIFORM_Z, TEST_UNIFORM_Z, TEST_UNIFORM_Z, TEST_UNIFORM_Z. Those helpers synthesize ACLE wrapper functions around intrinsics like `svaddp_f64` or the overloaded `sv*` forms, often in tied, untied, scalar-immediate, and predicate-policy variants. The expected backend mnemonics visible in this file include faddp, mov, movprfx, ....

## Control Flow
These files are declarative rather than algorithmic. Each comment block specifies the exact assembly regex for one helper function, and the following TEST macro instantiates that helper with the corresponding intrinsic call. The tests then rely on `check-function-bodies` to compare the compiled output against those regexes instead of executing code.

## Dependencies
The file depends on the ACLE test harness header `test_sve_acle.h`, GCC AArch64 SVE/SVE2 intrinsic support, and any target pragmas or dejagnu guards present in the source. Some variants also depend on feature gates such as `+sve-b16b16`, `+sve2p1`, or SME compatibility exclusions.

## Integration Points
These tests connect the user-facing ACLE intrinsic API to GCC builtin expansion, operand-tying decisions, register allocation, and final AArch64 instruction selection. The tied/untied cases are specifically aimed at `movprfx`, copy insertion, scalar lane materialization, and predicate-mode lowering.

## Risks
Because the oracle is an assembly regex, the test is sensitive to register-allocation strategy and legitimate alternative encodings. Real regressions include selecting the wrong mnemonic, dropping required `movprfx` setup, mishandling scalar immediates or lane moves, or requiring unavailable target features. Files with xfail comments also document known allocator-sensitive weak spots that can mask backend churn.

## Test/Build Signals

