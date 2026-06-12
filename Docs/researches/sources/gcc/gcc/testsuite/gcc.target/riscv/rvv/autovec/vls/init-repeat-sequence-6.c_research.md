# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/init-repeat-sequence-6.c

## Purpose
This file covers the same alternating repeat-sequence pattern for signed 64-bit integer vectors. Its purpose is slightly different from the narrower tests because the expected lowering mixes whole-vector moves and scalar insertion moves, reflecting 64-bit lane handling.

## Important APIs/Data Structures
The file uses `DEF_REPEAT` from `def.h` for `v16di`, `v32di`, `v64di`, `v128di`, and the larger trailing family implied by the final macro block. All cases use the same alternating `var0`/`var1` lane sequence over `int64_t`.

## Control Flow
There is no direct control flow in the file body. The compile-only harness expands macros, builds with RV64GCV flags, then performs three assembler checks: `vmv.v.x` into `v0` exactly twice, `vmv.s.x` into `v0` exactly three times, and no `vmv1r.v`.

## Dependencies
Dependencies visible from the source are `def.h`, DejaGnu directives, and the RVV backend controlled by `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8`. Macro internals are not available within the permitted file set.

## Integration Points
This test integrates with 64-bit fixed-length vector construction, where backend codegen may need a different mix of seed-vector creation and scalar-lane insertion than for narrower element sizes. The split scan between `vmv.v.x` and `vmv.s.x` makes that distinction explicit.

## Risks
This file is particularly sensitive to codegen rebalancing because it asserts two different opcode families with exact counts. It is also less self-evident than the neighboring repeat tests because the final expected pattern is not a single repeated instruction.

## Test/Build Signals
Compile-only success is defined by accepted RV64 RVV options, two `vmv.v.x` matches targeting `v0`, three `vmv.s.x` matches targeting `v0`, and zero `vmv1r.v` matches.
