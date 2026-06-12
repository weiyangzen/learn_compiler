# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/mulh-2.c

## Purpose
Compile-time RVV autovectorization regression that encodes a specific loop idiom and scans assembly for the expected vector instruction sequence.

## Important APIs/Data Structures
Key symbols: DEF_LOOP, TEST_ALL.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks; macro expansion manufactures the repetitive typed test variants rather than handwritten copies; the central loop is intentionally simple so GCC can vectorize it and map the idiom to RVV instructions.

## Dependencies
- local/system includes: stdint-gcc.h.
- DejaGnu directives: dg-do compile; dg-additional-options "-march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model".

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.
- reuses neighboring testsuite helpers: stdint-gcc.h.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.
- autovectorization coverage depends on optimization heuristics, RVV cost model choices, and vector-length configuration flags.

## Test/Build Signals
- mode/options: dg-do compile | dg-additional-options "-march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model"
- validation directives: { dg-final { scan-assembler-times {\tvmulh\.vv} 4 } } ; { dg-final { scan-assembler-times {\tvmulhu\.vv} 4 } }
