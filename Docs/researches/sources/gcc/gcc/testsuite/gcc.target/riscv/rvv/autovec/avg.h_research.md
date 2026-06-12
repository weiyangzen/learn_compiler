# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/avg.h

## Purpose
Supplies reusable RVV autovectorization helpers, data sets, or templates used by nearby compile-time and run-time vector tests.

## Important APIs/Data Structures
Key symbols: HAVE_DEFINED_AVG_H, DEF_AVG_0, DEF_AVG_0_WRAP, RUN_AVG_0, RUN_AVG_0_WRAP, DEF_AVG_1, DEF_AVG_1_WRAP, RUN_AVG_1, uint128_t, int128_t.
Data-bearing definitions: typedefs uint128_t, int128_t.

## Control Flow
macro expansion manufactures the repetitive typed test variants rather than handwritten copies; the central loop is intentionally simple so GCC can vectorize it and map the idiom to RVV instructions.

## Dependencies
- local/system includes: stdint.h.

## Integration Points
- reuses neighboring testsuite helpers: stdint.h.

## Risks
- autovectorization coverage depends on optimization heuristics, RVV cost model choices, and vector-length configuration flags.

## Test/Build Signals
- validation is compile success under the listed target options
