# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sat/sat_s_add_imm-run-1-i64.c

## Purpose
Runtime semantic test for saturating add. The file instantiates `DEF_SAT_S_ADD_IMM_FMT_1(0, int64_t, uint64_t,(-9223372036854775807ll - 1), INT64_MIN, INT64_MAX)`, `DEF_SAT_S_ADD_IMM_FMT_1(1, int64_t, uint64_t, 9223372036854775807ll, INT64_MIN, INT64_MAX)`, `DEF_SAT_S_ADD_IMM_FMT_1(2, int64_t, uint64_t, 100, INT64_MIN, INT64_MAX)`, and 2 more helper expansion(s) and validates edge cases with file-local expected values, aborting on the first mismatch.

## Important APIs/Data Structures
- Expands `DEF_SAT_S_ADD_IMM_FMT_1(0, int64_t, uint64_t,(-9223372036854775807ll - 1), INT64_MIN, INT64_MAX)`.
- Expands `DEF_SAT_S_ADD_IMM_FMT_1(1, int64_t, uint64_t, 9223372036854775807ll, INT64_MIN, INT64_MAX)`.
- Expands `DEF_SAT_S_ADD_IMM_FMT_1(2, int64_t, uint64_t, 100, INT64_MIN, INT64_MAX)`.
- Expands `DEF_SAT_S_ADD_IMM_FMT_1(3, int64_t, uint64_t, -100, INT64_MIN, INT64_MAX)`.
- Expands `DEF_SAT_S_ADD_IMM_FMT_1(4, int64_t, uint64_t, -1, INT64_MIN, INT64_MAX)`.
- Uses `#define T int64_t`.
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
