# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/fmax_zvfh_run-1.c

## Purpose
Run-time RVV autovectorization regression that executes a vectorizable loop pattern and aborts if the computed vector results diverge from the scalar reference.

## Important APIs/Data Structures
Key symbols: N, TEST_LOOP, __builtin_abort.
Builtins under test: __builtin_abort.

## Control Flow
the generated executable runs a self-checking harness and aborts on mismatches; the code uses explicit abort paths to signal semantic regressions; macro expansion manufactures the repetitive typed test variants rather than handwritten copies; the central loop is intentionally simple so GCC can vectorize it and map the idiom to RVV instructions.

## Dependencies
- local/system includes: math.h, fmax_zvfh-1.c.
- DejaGnu directives: dg-additional-options "-mrvv-vector-bits=scalable -fno-signaling-nans".

## Integration Points
- integrates with the target runtime harness and requires execution support for the selected RISC-V effective target.
- reuses neighboring testsuite helpers: math.h, fmax_zvfh-1.c.

## Risks
- run tests depend on target execution availability and exact edge-case semantics, so failures may reflect simulator/runtime setup as well as compiler bugs.
- autovectorization coverage depends on optimization heuristics, RVV cost model choices, and vector-length configuration flags.

## Test/Build Signals
- mode/options: dg-additional-options "-mrvv-vector-bits=scalable -fno-signaling-nans"
- validation comes from successful execution without hitting `abort`/`__builtin_abort`
