# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/bug-10.c

## Purpose
This runtime regression test is a targeted regression for a previously broken RVV path. It keeps the reduced trigger case in the testsuite so backend, intrinsic expander, or scheduler changes do not reintroduce the same miscompile, ICE, or wrong-code pattern.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vfmv_s_f_f16m4`, `__riscv_vmv_s_x_u32m8`, `__riscv_vsll_vx_u8m2`, `__riscv_vid_v_u8m2`. Compiler builtins under test: `__builtin_abort`. Key vector/data types: `vfloat16m4_t`, `vuint32m8_t`, `vuint8m2_t`. Defined functions: `main`.

## Control flow
The file defines 1 top-level function(s): `main`. Control flow includes 1 loop construct(s), which usually model repeated vector operations or force the backend to keep values live across iterations. The file also contains 3 conditional check(s), typically for runtime validation or abort-on-mismatch behavior. A `main` function drives end-to-end execution, initializes sample values, and aborts on observable mismatches.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv64gcv_zvfh -mabi=lp64d -O2 --param=vsetvl-strategy=optim -fno-schedule-insns -fno-schedule-insns2 -fno-schedule-fusion`. Effective-target guards require `rv64`, `riscv_v_ok`, `riscv_zvfh_ok`. The DejaGnu action is `run target rv64`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins. Runtime cases additionally depend on simulator or hardware execution for the selected RVV target, so they validate observable behavior rather than only assembler text.

## Risks
As a regression test, the risk is that later cleanups erase the minimal reproducer's sensitivity and allow the original bug class to return unnoticed.

## Test/build signals
Mode: `run target rv64`. Target gates: `rv64`, `riscv_v_ok`, `riscv_zvfh_ok`. Command-line options: `-march=rv64gcv_zvfh -mabi=lp64d -O2 --param=vsetvl-strategy=optim -fno-schedule-insns -fno-schedule-insns2 -fno-schedule-fusion`.
