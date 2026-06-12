# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/copysign-zvfh-run.c

## Purpose
Run-time RVV autovectorization regression that executes a vectorizable loop pattern and aborts if the computed vector results diverge from the scalar reference.

## Important APIs/Data Structures
Key symbols: main, SZ, EPS, RUN, RUN2, RUN3, RUN4, RUN5, RUN6, __builtin_fabs.
Builtins under test: __builtin_fabs.

## Control Flow
the generated executable runs a self-checking harness and aborts on mismatches; primary entry points in this file are main; the central loop is intentionally simple so GCC can vectorize it and map the idiom to RVV instructions.

## Dependencies
- local/system includes: copysign-template.h, assert.h.
- DejaGnu directives: dg-additional-options "-std=c99 -fno-vect-cost-model -mrvv-vector-bits=zvl -ffast-math".

## Integration Points
- integrates with the target runtime harness and requires execution support for the selected RISC-V effective target.
- reuses neighboring testsuite helpers: copysign-template.h, assert.h.

## Risks
- run tests depend on target execution availability and exact edge-case semantics, so failures may reflect simulator/runtime setup as well as compiler bugs.
- autovectorization coverage depends on optimization heuristics, RVV cost model choices, and vector-length configuration flags.

## Test/Build Signals
- mode/options: dg-additional-options "-std=c99 -fno-vect-cost-model -mrvv-vector-bits=zvl -ffast-math"
- validation comes from successful execution without hitting `abort`/`__builtin_abort`
