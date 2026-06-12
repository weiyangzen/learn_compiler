# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/sat/vec_sat_arith.h

## Purpose
This header is the shared implementation core for RVV saturating arithmetic autovec tests. It defines macro-generated loop kernels for signed and unsigned saturating add/subtract shapes, plus validation helpers that runtime tests reuse.

## Important APIs/data structures
Macro surface: HAVE_VEC_SAT_ARITH, VALIDATE_RESULT, DEF_VEC_SAT_U_ADD_FMT_1, DEF_VEC_SAT_U_ADD_FMT_2, DEF_VEC_SAT_U_ADD_FMT_3, DEF_VEC_SAT_U_ADD_FMT_4, DEF_VEC_SAT_U_ADD_FMT_5, DEF_VEC_SAT_U_ADD_FMT_6. File-scope state includes i, x, y, ret, overflow, max, val, sum.

## Control flow
Most control flow is emitted through macros: generated kernels iterate over `limit`, load scalar operands, compute overflow-aware results with comparisons or builtins such as `__builtin_add_overflow`, and store saturated outputs. The header itself contributes include guards and macro indirection rather than standalone test entry points. Visible structure counts: 56 loop construct(s), 65 conditional construct(s), 0 `goto` use(s). Attributes appear 52 time(s), usually to freeze inlining/cloning and keep the source shape stable for vectorization.

## Dependencies
Includes: stdint-gcc.h, stdbool.h. The saturating-arithmetic cases depend on shared helper headers in the same `sat/` directory for macro expansion, data fixtures, and runtime validation.

## Integration points
Compile-only `vec_sat_*` tests instantiate specific macro forms from this header and then assert optimized-tree `.SAT_*` markers or RVV instructions. Runtime `vec_sat_*run*` cases pair the same generated kernels with data fixtures and small harness headers to verify numerical results.

## Risks
Because many test files are thin macro instantiations, defects in this header can invalidate entire families at once. Risk areas are signed-overflow modeling, immediate-range edge cases, type widening/narrowing assumptions, and accidental changes that preserve scalar semantics but stop matching the vectorizer pattern.

## Test/build signals
Runtime self-checks use `__builtin_abort` in 1 location(s). Visible size signals: 1080 source lines, 56 loop construct(s), 65 conditional construct(s), 52 attribute marker(s).
