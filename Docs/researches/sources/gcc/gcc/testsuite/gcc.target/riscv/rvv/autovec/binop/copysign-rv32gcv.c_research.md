# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/copysign-rv32gcv.c

## Purpose
Compile-time RVV autovectorization regression that encodes a specific loop idiom and scans assembly for the expected vector instruction sequence.

## Important APIs/Data Structures
The file mostly relies on a tiny standalone function set plus embedded DejaGnu directives rather than reusable APIs.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks.

## Dependencies
- local/system includes: copysign-template.h.
- DejaGnu directives: dg-do compile; dg-additional-options "-std=c99 -O3 -fno-vect-cost-model -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=zvl -ffast-math".

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.
- reuses neighboring testsuite helpers: copysign-template.h.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.
- autovectorization coverage depends on optimization heuristics, RVV cost model choices, and vector-length configuration flags.

## Test/Build Signals
- mode/options: dg-do compile | dg-additional-options "-std=c99 -O3 -fno-vect-cost-model -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=zvl -ffast-math"
- validation directives: { dg-final { scan-assembler-times {\tvfsgnj\.vv} 6 } } ; { dg-final { scan-assembler-times {\tvfsgnjx\.vv} 3 } } ; { dg-final { scan-assembler-times {\tvfsgnjn\.vv} 6 } }
