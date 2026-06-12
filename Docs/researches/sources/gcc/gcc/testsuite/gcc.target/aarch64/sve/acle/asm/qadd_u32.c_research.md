# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/qadd_u32.c

## Purpose
This file checks saturating add lowering for `svqadd_u32` on unsigned 32-bit lanes. It covers vector-vector operations, duplicated scalar operands, immediate encodings, and edge constants that force the backend to choose between direct immediates and synthesized temporaries.

## Important APIs/Data Structures
- Harness macros used here: `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`.
- ACLE intrinsics exercised: `svqadd_u32`, `svqadd`, `svqadd_n_u32`.
- Types visible in the test surface: `svuint32_t`, `uint32_t`.

## Control Flow
Each wrapper is straight-line. It may duplicate a scalar operand into a vector register, move-prefix an untied destination, emit a saturating add, and return. Negative immediates are still accepted at the C level, but the backend must materialize those constants and feed them to `uqadd` because there is no direct unsigned subtract alias in this test.

## Dependencies
- `test_sve_acle.h` provides the `TEST_*` macro harness, fixed register naming conventions, and ACLE declaration context.
- The file relies on the AArch64 SVE instruction selector recognizing the typed ACLE builtin and choosing the matching arithmetic encoding.

## Integration Points
- It covers both arithmetic lowering and constant handling, so regressions can come from either the saturating-add expander or the immediate/constant materialization rules for vector lanes.

## Risks
- Unsigned files stress constant synthesis for negative immediates. Backend changes that choose different temporary-lane materialization sequences can cause churn here.
- Because the tests cover both scalar duplication and vector-vector forms, register-class mismatches can surface separately from arithmetic opcode selection.

## Test/Build Signals
- 127 lines in the source file
- 13 macro-generated test cases
- primary harness macros: `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`
- includes: `"test_sve_acle.h"`
- observed key mnemonics: `uqadd`, `ret`, `mov`, `movprfx`
- pass/fail signal is the `check-function-bodies` DejaGnu match against the regex comments rather than runtime execution
