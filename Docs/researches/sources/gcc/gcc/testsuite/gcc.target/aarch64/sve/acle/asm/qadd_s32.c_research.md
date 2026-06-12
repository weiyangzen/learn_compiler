# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/qadd_s32.c

## Purpose
This file checks saturating add lowering for `svqadd_s32` on signed 32-bit lanes. It covers vector-vector operations, duplicated scalar operands, immediate encodings, and edge constants that force the backend to choose between direct immediates and synthesized temporaries.

## Important APIs/Data Structures
- Harness macros used here: `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`.
- ACLE intrinsics exercised: `svqadd_s32`, `svqadd`, `svqadd_n_s32`.
- Types visible in the test surface: `svint32_t`, `int32_t`.

## Control Flow
Each wrapper is straight-line. It may duplicate a scalar operand into a vector register, move-prefix an untied destination, emit a saturating add, and return. Negative immediates are expected to canonicalize to `sqsub`, so part of the control flow under test is the compiler's algebraic rewrite before final emission.

## Dependencies
- `test_sve_acle.h` provides the `TEST_*` macro harness, fixed register naming conventions, and ACLE declaration context.
- The file relies on the AArch64 SVE instruction selector recognizing the typed ACLE builtin and choosing the matching arithmetic encoding.

## Integration Points
- It covers both arithmetic lowering and constant handling, so regressions can come from either the saturating-add expander or the immediate/constant materialization rules for vector lanes.

## Risks
- Negative-immediate cases depend on GCC rewriting the operation to `sqsub`. A change in canonicalization would invalidate those regexes first.
- Because the tests cover both scalar duplication and vector-vector forms, register-class mismatches can surface separately from arithmetic opcode selection.

## Test/Build Signals
- 124 lines in the source file
- 13 macro-generated test cases
- primary harness macros: `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`
- includes: `"test_sve_acle.h"`
- observed key mnemonics: `sqadd`, `ret`, `mov`, `movprfx`, `sqsub`
- pass/fail signal is the `check-function-bodies` DejaGnu match against the regex comments rather than runtime execution
