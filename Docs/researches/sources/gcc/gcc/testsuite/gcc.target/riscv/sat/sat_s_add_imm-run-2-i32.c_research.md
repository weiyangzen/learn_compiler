# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sat/sat_s_add_imm-run-2-i32.c

## Purpose
Runtime semantic test for saturating add. The file instantiates `DEF_SAT_S_ADD_IMM_FMT_2(0, int32_t, uint32_t, -2147483648, INT32_MIN, INT32_MAX)`, `DEF_SAT_S_ADD_IMM_FMT_2(1, int32_t, uint32_t, 2147483647, INT32_MIN, INT32_MAX)`, `DEF_SAT_S_ADD_IMM_FMT_2(2, int32_t, uint32_t, 100, INT32_MIN, INT32_MAX)`, and 2 more helper expansion(s) and validates edge cases with file-local expected values, aborting on the first mismatch.

## Important APIs/Data Structures
- Expands `DEF_SAT_S_ADD_IMM_FMT_2(0, int32_t, uint32_t, -2147483648, INT32_MIN, INT32_MAX)`.
- Expands `DEF_SAT_S_ADD_IMM_FMT_2(1, int32_t, uint32_t, 2147483647, INT32_MIN, INT32_MAX)`.
- Expands `DEF_SAT_S_ADD_IMM_FMT_2(2, int32_t, uint32_t, 100, INT32_MIN, INT32_MAX)`.
- Expands `DEF_SAT_S_ADD_IMM_FMT_2(3, int32_t, uint32_t, -100, INT32_MIN, INT32_MAX)`.
- Expands `DEF_SAT_S_ADD_IMM_FMT_2(4, int32_t, uint32_t, -1, INT32_MIN, INT32_MAX)`.
- Uses `#define T int32_t`.
- `d` is a local edge-case table with 10 row(s).

## Control Flow
The file defines its own `main()` and issues 11 explicit `RUN(...)` checks. `d` has 10 row(s); each call compares one saturated result against a literal expectation and falls back to `__builtin_abort()` on failure.

## Dependencies
- Includes "sat_arith.h".
- Relies on the DejaGNU action `run`.

## Integration Points
- `sat_arith.h` provides the macro templates that materialize the helper under test.

## Risks
- Runtime coverage is only as strong as the selected edge-case table, so missing corner values may hide target-specific saturation bugs.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-additional-options`: `-std=c99`.
