# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vx_vaadd-run-1-u64.c

## Purpose
This translation unit instantiates a binary `vx_vf` runtime test for `avg_floor` on `uint64_t` and hands execution to the shared binary harness.

## Important APIs/Data Structures
- `T` is defined as `uint64_t` and `NAME` as `avg_floor`.
- Includes `vx_binary.h`, `vx_binary_data.h`, and finally `vx_binary_run.h`.
- `TEST_DATA` resolves to `TEST_BINARY_DATA_WRAP(T, NAME)`.
- `FUNC` is set to `AVG_FLOOR_FUNC_WRAP(T)`, which selects the helper implementation referenced by the binary template layer.
- ``DEF_VX_BINARY_CASE_2_WRAP` wraps the helper selected by `AVG_FLOOR_FUNC_WRAP(T)`.`
- `TEST_RUN` is a local wrapper around the generated binary entry point before `vx_binary_run.h` contributes `main()`.

## Control Flow
Preprocessing first expands the local macro definitions into a concrete test function, and then the included harness contributes `main()`. At runtime the harness iterates over every record in `TEST_BINARY_DATA_WRAP(T, NAME)`, extracts the scalar operand and vector inputs expected by this test shape, invokes `TEST_RUN`, and aborts on the first lane mismatch. The runtime call goes through `AVG_FLOOR_FUNC_WRAP(T)`, so the exact lane expression lives in unlisted `vx_binary.h`; from the helper name this case appears to cover a specialized vector-scalar helper for `avg_floor`.

## Dependencies
It depends on `vx_binary.h` for the code-generation macros, `vx_binary_data.h` for the `TEST_BINARY_DATA_WRAP(T, NAME)` dataset, and `vx_binary_run.h` for `main()`. The DejaGnu directives also tie it to GCC's RISC-V vector runtime test environment.

## Integration Points
The file is one leaf in the `gcc.target/riscv/rvv/autovec/vx_vf` test matrix: it specializes the shared binary scaffolding to one type/operation pair, then exposes the result as a `dg-do run` case. `--param=gpr2vr-cost=0` signals that the test wants RVV vectorization to be inexpensive during compilation.

## Risks
This file is only a thin specialization layer, so its correctness depends heavily on include order and macro naming discipline. The chosen dataset is operation-specific and often exercises edge values, so a mismatched `NAME`, `T`, or helper macro can create confusing false failures. For helper-based cases, the observable semantics are partially hidden because `vx_binary.h` is outside the allowed source set; only the macro names and selected dataset are visible here. The runtime assertion model also checks values only; it does not prove a particular RVV instruction mnemonic was emitted.

## Test/Build Signals
- DejaGnu execution directive: `dg-do run { target { riscv_v && rv64 } }`.
- Extra compiler options: `dg-additional-options "-std=c99 --param=gpr2vr-cost=0"`.
- The final executable path is implicit in the GCC testsuite flow; success means the generated `main()` returns `0`, and failure means `__builtin_abort()` in the shared harness.
