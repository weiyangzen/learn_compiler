# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/qdecb_pat_u32.c

## Purpose
This file validates patterned `svqdecb_pat_n_u32` lowering. It ensures GCC maps scalar counter updates to the correct `qdecb` form for the chosen signedness/width while preserving both multiplier immediates and `SV_*` pattern enums.

## Important APIs/Data Structures
- Harness macros used here: `TEST_UNIFORM_S`.
- ACLE intrinsics exercised: `svqdecb_pat_n_u32`, `svqdecb_pat`.
- Types visible in the test surface: `uint32_t`.
- Pattern/cache-policy enums referenced directly: `SV_POW2`, `SV_VL1`, `SV_VL2`, `SV_VL3`, `SV_VL4`, `SV_VL5`, `SV_VL6`, `SV_VL7`, `SV_VL8`, `SV_VL16`, `SV_VL32`, `SV_VL64`. Additional enums appear later in the matrix.

## Control Flow
These wrappers are scalar and linear. They optionally copy the incoming scalar counter to the return register, issue one decrement-by-vector-length instruction, and return. The matrix of tests varies only the multiplier immediate and, for patterned files, the explicit `SV_*` pattern operand.

## Dependencies
- `test_sve_acle.h` provides the `TEST_*` macro harness, fixed register naming conventions, and ACLE declaration context.
- The file relies on the AArch64 SVE instruction selector recognizing the typed ACLE builtin and choosing the matching arithmetic encoding.

## Integration Points
- It targets the scalar-counter intrinsics that sit at the boundary between ACLE loop-control helpers and backend encodings for vector-length-scaled decrement instructions.
- Pattern enums appearing in this file include `SV_POW2`, `SV_VL1`, `SV_VL2`, `SV_VL3`, `SV_VL4`, `SV_VL5`, `SV_VL6`, `SV_VL7`, which means the test also guards enum-to-assembly spelling.

## Risks
- These tests cover edge multiplier values such as `1`, `15`, and `16`; immediate-range handling is therefore part of the contract, not just the opcode choice.
- Patterned files also depend on enum spelling stability (`pow2`, `vl*`, `mul*`, `all`) in the printed assembly.

## Test/Build Signals
- 203 lines in the source file
- 22 macro-generated test cases
- primary harness macros: `TEST_UNIFORM_S`
- includes: `"test_sve_acle.h"`
- observed key mnemonics: `uqdecb`, `ret`, `mov`
- pass/fail signal is the `check-function-bodies` DejaGnu match against the regex comments rather than runtime execution
