# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/ior-1.c

## Purpose
This file validates autovectorized bitwise OR between two vectors of the same type and length. It spans signed integer element sizes from 8 to 64 bits and many fixed vector lengths to ensure GCC consistently selects RVV vector-vector OR instructions.

## Important APIs/Data Structures
The file uses `DEF_OP_VV` from `def.h` with the operator token `|`. It instantiates `int8_t`, `int16_t`, `int32_t`, and `int64_t` cases across descending maximum vector counts, from 4096-byte coverage at 8-bit lanes down to 512-element coverage at 64-bit lanes.

## Control Flow
There is no explicit code beyond macro invocations. The DejaGnu harness compiles with `-fno-schedule-insns -fno-schedule-insns2` to stabilize assembly shape, then scans for `vor.vv` exactly 42 times and rejects any `csrr` instructions.

## Dependencies
Visible dependencies are `def.h`, DejaGnu directives, and the RVV backend selected by `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8`. The disabled schedulers are part of the dependency picture because they reduce post-selection instruction movement.

## Integration Points
This test integrates with autovectorized lowering of plain C bitwise OR on fixed-length vectors. The `vor.vv` check ties front-end operator handling to the RVV vector-vector OR instruction path.

## Risks
The file instantiates more cases than the final `vor.vv` count, so the test depends on a specific mix of vectorized and non-vectorized widths in current GCC behavior. That makes it vulnerable to heuristic changes that alter only a few widths or produce equivalent code with different scheduling artifacts.

## Test/Build Signals
Compile-only success requires exactly 42 `vor.vv` matches and no `csrr` in the final assembly. The scheduler-disabling flags make those counts more reproducible across backend changes.
