# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-shift-sameimm-vec.c

## Purpose
This file tests how LSX variable shift builtins behave when every lane of the shift-count vector holds the same out-of-range immediate-like value. The expected behavior is canonicalization to legal lane-width-specific shift amounts in the emitted immediate instructions.

## Important APIs/data structures
It defines four vector types: `v16i8`, `v8i16`, `v4i32`, and `v2i64`. The helper macros `TWICE`, `V16I8_RVAL`, `V8I16_RVAL`, `V4I32_RVAL`, `V2I64_RVAL`, and `TEST_FUNC` generate repeated constant vectors and wrapper functions. The builtins under test are `__builtin_lsx_vsll_*`, `__builtin_lsx_vsrl_*`, and `__builtin_lsx_vsra_*`.

## Control flow
Each generated function takes a vector value and returns the result of shifting it by a second vector whose elements are all `65` or `-65`. The file is assembled, not just compiled, and the final checks look for normalized immediates such as `1`, `7`, `15`, `31`, and `63` in `vslli.*`, `vsrli.*`, and `vsrai.*` instructions.

## Dependencies
It depends on constant folding and LSX pattern selection being able to detect the repeated same-count vector and lower it to immediate shift forms. It also relies on operand normalization semantics for lane-width modulo behavior.

## Integration points
This test bridges frontend constant-vector construction, builtin expansion, and backend combine logic that recognizes "all lanes equal" shift counts. It is specifically about codegen canonicalization, not runtime correctness through execution.

## Risks
The file is sensitive to backend implementation strategy. If GCC emits semantically equivalent non-immediate forms, the test fails even if behavior is correct. Conversely, matching the normalized immediate does not prove every edge case of shift overflow is semantically correct.

## Test/build signals
The test uses `dg-do assemble` with `-mlsx -O2 -save-temps`. Passing assembly must contain the exact normalized immediate patterns for byte, halfword, word, and doubleword shifts across left, logical right, and arithmetic right variants.
