# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/avg_floor-run-1-i64-from-i128.c

## Purpose
Run-time RVV autovectorization regression that executes a vectorizable loop pattern and aborts if the computed vector results diverge from the scalar reference.

## Important APIs/Data Structures
Key symbols: WT, NT, NAME, TEST_DATA, TEST_RUN.

## Control Flow
the generated executable runs a self-checking harness and aborts on mismatches; macro expansion manufactures the repetitive typed test variants rather than handwritten copies.

## Dependencies
- local/system includes: avg.h, avg_data.h, avg_run.h.
- DejaGnu directives: dg-additional-options "-std=c99 -O3 -Wno-pedantic".

## Integration Points
- integrates with the target runtime harness and requires execution support for the selected RISC-V effective target.
- reuses neighboring testsuite helpers: avg.h, avg_data.h, avg_run.h.

## Risks
- run tests depend on target execution availability and exact edge-case semantics, so failures may reflect simulator/runtime setup as well as compiler bugs.
- autovectorization coverage depends on optimization heuristics, RVV cost model choices, and vector-length configuration flags.

## Test/Build Signals
- mode/options: dg-additional-options "-std=c99 -O3 -Wno-pedantic"
- validation comes from successful execution without hitting `abort`/`__builtin_abort`
