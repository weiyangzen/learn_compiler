# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/abs-rv32gcv.c

## Purpose
This compile-only wrapper checks RVV lowering of the shared absolute-value template. It ensures GCC emits the expected mix of integer negate/max patterns and floating-point `vfabs` operations.

## Important APIs/Data Structures
It introduces no new loop body and simply includes `abs-template.h`, which defines the `vabs_<TYPE>` family. The meaningful local contract is the set of final assembler scans.

## Control Flow
All executable control flow comes from the included template. This wrapper exists only to bind a concrete RV32 or RV64 target/ABI and check the resulting instruction selection.

## Dependencies
Its local dependency is `abs-template.h`. The codegen contract depends on the target-specific RVV options and `-ffast-math`.

## Integration Points
It is the compile-time partner of the `abs-run.c` and `abs-zvfh-run.c` runtime tests, covering opcode selection while the run files cover semantics.

## Risks
The instruction-count checks are exact, so backend improvements or alternative canonicalization of absolute value can require test updates. The only real local distinction between the two files is target word size and ABI.

## Test/Build Signals
The decisive signals are `dg-do compile`, `-std=c99 -fno-vect-cost-model -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=zvl -ffast-math`, `assembler vseti?vli [a-z0-9,]+,ta,ma x7`, `assembler vrsub.vi x4`, `assembler vmax.vv\sv[0-9]+,v[0-9]+,v[0-9]+ x4`, `assembler vfabs.v x3`.
