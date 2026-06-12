# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sat/sat_s_trunc-run-4-i32-to-i16.c

## Purpose
Runtime semantic test for saturating truncate. The file binds shared datasets to `DEF_SAT_S_TRUNC_FMT_4_WRAP(T1, T2, INT16_MIN, INT16_MAX)` and checks that the generated helper returns the expected clamped result on the permitted RISC-V targets.

## Important APIs/Data Structures
- Expands `DEF_SAT_S_TRUNC_FMT_4_WRAP(T1, T2, INT16_MIN, INT16_MAX)`.
- Uses `#define T1 int16_t`.
- Uses `#define T2 int32_t`.
- Uses `#define DATA TEST_UNARY_DATA_WRAP(T1, T2)`.
- Uses `#define T TEST_UNARY_STRUCT_DECL(T1, T2)`.
- Shared test-vector structs and arrays come from `sat_arith_data.h` through the `DATA` macro binding in this file.

## Control Flow
The file delegates `main()` to `scalar_sat_unary.h` after binding `DATA=TEST_UNARY_DATA_WRAP(T1, T2)` and `RUN_UNARY`. The harness walks each unary conversion sample and aborts on the first non-saturating answer.

## Dependencies
- Includes "sat_arith.h".
- Includes "sat_arith_data.h".
- Includes "scalar_sat_unary.h".
- Target coverage is constrained to RV32-relevant RISC-V configurations.

## Integration Points
- `sat_arith.h` provides the macro templates that materialize the helper under test.
- `sat_arith_data.h` contributes shared edge-case vectors so many runtime files can reuse the same semantic oracle.
- `scalar_sat_unary.h` supplies the generic unary `main()` loop once `DATA`, `T`, and `RUN_UNARY` are defined.

## Risks
- Runtime coverage is only as strong as the selected edge-case table, so missing corner values may hide target-specific saturation bugs.

## Test/Build Signals
- `dg-additional-options`: `-std=c99`.
