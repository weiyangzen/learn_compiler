# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sat/sat_s_sub-run-3-i16.c

## Purpose
Runtime semantic test for saturating subtract. The file binds shared datasets to `DEF_SAT_S_SUB_FMT_3_WRAP(T1, T2, INT16_MIN, INT16_MAX)` and checks that the generated helper returns the expected clamped result on the permitted RISC-V targets.

## Important APIs/Data Structures
- Expands `DEF_SAT_S_SUB_FMT_3_WRAP(T1, T2, INT16_MIN, INT16_MAX)`.
- Uses `#define T1 int16_t`.
- Uses `#define T2 uint16_t`.
- Uses `#define DATA TEST_BINARY_DATA_WRAP(T1, sssub)`.
- Uses `#define T TEST_BINARY_STRUCT_DECL(T1, sssub)`.
- Shared test-vector structs and arrays come from `sat_arith_data.h` through the `DATA` macro binding in this file.

## Control Flow
The file does not define `main()` directly. Instead it configures the shared binary harness with `DATA=TEST_BINARY_DATA_WRAP(T1, sssub)` and `RUN_BINARY`, then `scalar_sat_binary_run_xxx.h` iterates each test row and aborts if one computed result differs from `expect`.

## Dependencies
- Includes "sat_arith.h".
- Includes "sat_arith_data.h".
- Includes "scalar_sat_binary_run_xxx.h".
- Target coverage is constrained to RV32-relevant RISC-V configurations.

## Integration Points
- `sat_arith.h` provides the macro templates that materialize the helper under test.
- `sat_arith_data.h` contributes shared edge-case vectors so many runtime files can reuse the same semantic oracle.
- `scalar_sat_binary_run_xxx.h` supplies the generic binary `main()` loop once `DATA`, `T`, and `RUN_BINARY` are defined.

## Risks
- Runtime coverage is only as strong as the selected edge-case table, so missing corner values may hide target-specific saturation bugs.

## Test/Build Signals
- `dg-additional-options`: `-std=c99`.
