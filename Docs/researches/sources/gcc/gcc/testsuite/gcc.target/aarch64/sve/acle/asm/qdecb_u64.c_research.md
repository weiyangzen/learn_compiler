# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/qdecb_u64.c

## Purpose
This file validates plain `svqdecb_n_u64` lowering. The test is intentionally small and concentrates on how GCC encodes the default-pattern decrement and its allowed multiplier immediates for the selected scalar type.

## Important APIs/Data Structures
- Harness macros used here: `TEST_UNIFORM_S`.
- ACLE intrinsics exercised: `svqdecb_n_u64`, `svqdecb`.
- Types visible in the test surface: `uint64_t`.

## Control Flow
These wrappers are scalar and linear. They optionally copy the incoming scalar counter to the return register, issue one decrement-by-vector-length instruction, and return. The matrix of tests varies only the multiplier immediate and, for patterned files, the explicit `SV_*` pattern operand.

## Dependencies
- `test_sve_acle.h` provides the `TEST_*` macro harness, fixed register naming conventions, and ACLE declaration context.
- The file relies on the AArch64 SVE instruction selector recognizing the typed ACLE builtin and choosing the matching arithmetic encoding.

## Integration Points
- It targets the scalar-counter intrinsics that sit at the boundary between ACLE loop-control helpers and backend encodings for vector-length-scaled decrement instructions.

## Risks
- These tests cover edge multiplier values such as `1`, `15`, and `16`; immediate-range handling is therefore part of the contract, not just the opcode choice.

## Test/Build Signals
- 59 lines in the source file
- 6 macro-generated test cases
- primary harness macros: `TEST_UNIFORM_S`
- includes: `"test_sve_acle.h"`
- observed key mnemonics: `uqdecb`, `ret`, `mov`
- pass/fail signal is the `check-function-bodies` DejaGnu match against the regex comments rather than runtime execution
