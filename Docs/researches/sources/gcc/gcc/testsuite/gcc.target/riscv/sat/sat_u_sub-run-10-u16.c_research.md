# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sat/sat_u_sub-run-10-u16.c

## Purpose
Runtime semantic test for saturating subtract. The file instantiates `DEF_SAT_U_SUB_FMT_10(T)` and validates edge cases with file-local expected values, aborting on the first mismatch.

## Important APIs/Data Structures
- Expands `DEF_SAT_U_SUB_FMT_10(T)`.
- Uses `#define T uint16_t`.
- Uses `#define RUN_SAT_BINARY RUN_SAT_U_SUB_FMT_10`.
- `test_data` is a local edge-case table with 10 row(s).

## Control Flow
The file supplies `RUN_SAT_U_SUB_FMT_10` plus a local `test_data` table. The shared `scalar_sat_binary.h` harness drives the helper over 10 local rows and aborts if any expected result is missed.

## Dependencies
- Includes "sat_arith.h".
- Includes "scalar_sat_binary.h".
- Target coverage is constrained to RV32-relevant RISC-V configurations.

## Integration Points
- `sat_arith.h` provides the macro templates that materialize the helper under test.
- `scalar_sat_binary.h` consumes `RUN_SAT_BINARY` and `test_data` to execute a local binary test table.

## Risks
- Runtime coverage is only as strong as the selected edge-case table, so missing corner values may hide target-specific saturation bugs.

## Test/Build Signals
- `dg-additional-options`: `-std=c99`.
