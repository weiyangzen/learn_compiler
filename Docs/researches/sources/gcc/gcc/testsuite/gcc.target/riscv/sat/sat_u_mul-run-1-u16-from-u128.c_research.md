# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sat/sat_u_mul-run-1-u16-from-u128.c

## Purpose
Runtime semantic test for saturating multiply. The file binds shared datasets to `DEF_SAT_U_MUL_FMT_1_WRAP(NT, WT)` and checks that the generated helper returns the expected clamped result on the permitted RISC-V targets.

## Important APIs/Data Structures
- Expands `DEF_SAT_U_MUL_FMT_1_WRAP(NT, WT)`.
- Uses `#define NT uint16_t`.
- Uses `#define WT uint128_t`.
- Uses `#define NAME usmul`.
- Uses `#define DATA TEST_BINARY_DATA_WRAP(NT, NAME)`.
- Uses `#define T TEST_BINARY_STRUCT_DECL_WRAP(NT, NAME)`.
- Shared test-vector structs and arrays come from `sat_arith_data.h` through the `DATA` macro binding in this file.

## Control Flow
The file does not define `main()` directly. Instead it configures the shared binary harness with `DATA=TEST_BINARY_DATA_WRAP(NT, NAME)` and `RUN_BINARY`, then `scalar_sat_binary_run_xxx.h` iterates each test row and aborts if one computed result differs from `expect`.

## Dependencies
- Includes "sat_arith.h".
- Includes "sat_arith_data.h".
- Includes "scalar_sat_binary_run_xxx.h".
- Target coverage is constrained to RV64-relevant RISC-V configurations.

## Integration Points
- `sat_arith.h` provides the macro templates that materialize the helper under test.
- `sat_arith_data.h` contributes shared edge-case vectors so many runtime files can reuse the same semantic oracle.
- `scalar_sat_binary_run_xxx.h` supplies the generic binary `main()` loop once `DATA`, `T`, and `RUN_BINARY` are defined.

## Risks
- Runtime coverage is only as strong as the selected edge-case table, so missing corner values may hide target-specific saturation bugs.
- This variant is RV64-specific, usually because widened intermediates or ABI details differ from RV32 lowering.

## Test/Build Signals
- `dg-additional-options`: `-std=c99`.
