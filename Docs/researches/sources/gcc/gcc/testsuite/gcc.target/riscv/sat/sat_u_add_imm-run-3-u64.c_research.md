# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sat/sat_u_add_imm-run-3-u64.c

## Purpose
Runtime semantic test for saturating add. The file instantiates `DEF_SAT_U_ADD_IMM_FMT_3(uint64_t, 0)`, `DEF_SAT_U_ADD_IMM_FMT_3(uint64_t, 1)`, `DEF_SAT_U_ADD_IMM_FMT_3(uint64_t, 18446744073709551614u)`, and 1 more helper expansion(s) and validates edge cases with file-local expected values, aborting on the first mismatch.

## Important APIs/Data Structures
- Expands `DEF_SAT_U_ADD_IMM_FMT_3(uint64_t, 0)`.
- Expands `DEF_SAT_U_ADD_IMM_FMT_3(uint64_t, 1)`.
- Expands `DEF_SAT_U_ADD_IMM_FMT_3(uint64_t, 18446744073709551614u)`.
- Expands `DEF_SAT_U_ADD_IMM_FMT_3(uint64_t, 18446744073709551615u)`.
- Uses `#define T uint64_t`.
- `d` is a local edge-case table with 10 row(s).

## Control Flow
The file defines its own `main()` and issues 11 explicit `RUN(...)` checks. `d` has 10 row(s); each call compares one saturated result against a literal expectation and falls back to `__builtin_abort()` on failure.

## Dependencies
- Includes "sat_arith.h".
- Target coverage is constrained to RV32-relevant RISC-V configurations.

## Integration Points
- `sat_arith.h` provides the macro templates that materialize the helper under test.

## Risks
- Runtime coverage is only as strong as the selected edge-case table, so missing corner values may hide target-specific saturation bugs.

## Test/Build Signals
- `dg-additional-options`: `-std=c99`.
