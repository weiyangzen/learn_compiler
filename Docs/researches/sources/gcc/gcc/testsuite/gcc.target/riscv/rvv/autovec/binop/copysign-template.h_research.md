# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/copysign-template.h

## Purpose
Supplies reusable RVV autovectorization helpers, data sets, or templates used by nearby compile-time and run-time vector tests.

## Important APIs/Data Structures
Key symbols: TEST_TYPE, TEST_TYPE2, TEST_TYPE3, TEST_TYPE4, TEST_TYPE5, TEST_TYPE6, TEST_ALL, __builtin_copysign.
Builtins under test: __builtin_copysign.

## Control Flow
macro expansion manufactures the repetitive typed test variants rather than handwritten copies; the central loop is intentionally simple so GCC can vectorize it and map the idiom to RVV instructions.

## Dependencies
- local/system includes: stdint-gcc.h.

## Integration Points
- reuses neighboring testsuite helpers: stdint-gcc.h.

## Risks
- autovectorization coverage depends on optimization heuristics, RVV cost model choices, and vector-length configuration flags.

## Test/Build Signals
- validation is compile success under the listed target options
