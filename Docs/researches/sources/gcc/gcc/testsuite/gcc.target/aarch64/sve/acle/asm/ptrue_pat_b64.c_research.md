# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/ptrue_pat_b64.c

## Purpose
This file verifies pattern-based predicate construction for `svptrue_pat_b64`. It walks the supported `SV_*` pattern enums and confirms that GCC prints the right `ptrue` pattern operand for the requested predicate granularity.

## Important APIs/Data Structures
- Harness macros used here: `TEST_UNIFORM_P`.
- ACLE intrinsics exercised: `svptrue_pat_b64`.
- Types visible in the test surface: None beyond the generic SVE test harness..
- Pattern/cache-policy enums referenced directly: `SV_POW2`, `SV_VL1`, `SV_VL2`, `SV_VL3`, `SV_VL4`, `SV_VL5`, `SV_VL6`, `SV_VL7`, `SV_VL8`, `SV_VL16`, `SV_VL32`, `SV_VL64`. Additional enums appear later in the matrix.

## Control Flow
Every wrapper is one `ptrue` plus `ret`. The only changing inputs are the pattern enum and the predicate granularity encoded in the intrinsic name, which makes the file a compact matrix of pattern-to-assembly mappings.

## Dependencies
- `test_sve_acle.h` provides the `TEST_*` macro harness, fixed register naming conventions, and ACLE declaration context.
- The backend must support SVE predicate and vector logical instructions for the lane width encoded by the intrinsic name.

## Integration Points
- It feeds the predicate-construction/test portion of the backend, where condition flags, predicate granularity, and alias encodings must stay consistent with the ACLE surface API.
- Pattern enums appearing in this file include `SV_POW2`, `SV_VL1`, `SV_VL2`, `SV_VL3`, `SV_VL4`, `SV_VL5`, `SV_VL6`, `SV_VL7`, which means the test also guards enum-to-assembly spelling.

## Risks
- These are very small tests, so any front-end or assembler alias change immediately surfaces as an assembly mismatch. There is no extra computation to hide the regression.

## Test/Build Signals
- 157 lines in the source file
- 17 macro-generated test cases
- primary harness macros: `TEST_UNIFORM_P`
- includes: `"test_sve_acle.h"`
- observed key mnemonics: `ptrue`, `ret`
- pass/fail signal is the `check-function-bodies` DejaGnu match against the regex comments rather than runtime execution
