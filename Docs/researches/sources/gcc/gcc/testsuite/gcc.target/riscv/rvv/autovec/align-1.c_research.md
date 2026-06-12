# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/align-1.c

## Purpose
Compile-time RVV autovectorization regression that encodes a specific loop idiom and scans assembly for the expected vector instruction sequence.

## Important APIs/Data Structures
Key symbols: f.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks; primary entry points in this file are f; the central loop is intentionally simple so GCC can vectorize it and map the idiom to RVV instructions.

## Dependencies
- DejaGnu directives: dg-do compile; dg-options "-march=rv32gcv -mabi=ilp32d -O3 -mrvv-vector-bits=scalable".

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.
- autovectorization coverage depends on optimization heuristics, RVV cost model choices, and vector-length configuration flags.

## Test/Build Signals
- mode/options: dg-do compile | dg-options "-march=rv32gcv -mabi=ilp32d -O3 -mrvv-vector-bits=scalable"
- validation directives: { dg-final { scan-assembler-not {\mlw} } } ; { dg-final { scan-assembler-not {\msw} } }
