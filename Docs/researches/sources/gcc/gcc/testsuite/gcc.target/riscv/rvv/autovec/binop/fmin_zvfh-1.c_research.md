# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/fmin_zvfh-1.c

## Purpose
Compile-time RVV autovectorization regression that encodes a specific loop idiom and scans assembly for the expected vector instruction sequence.

## Important APIs/Data Structures
Key symbols: FN, __builtin_fmin.
Builtins under test: __builtin_fmin.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks.

## Dependencies
- local/system includes: stdint-gcc.h, fmax_zvfh-1.c.
- DejaGnu directives: dg-do compile; dg-additional-options "-march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable --param vect-epilogues-nomask=0 -fno-signaling-nans".

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.
- reuses neighboring testsuite helpers: stdint-gcc.h, fmax_zvfh-1.c.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.
- autovectorization coverage depends on optimization heuristics, RVV cost model choices, and vector-length configuration flags.

## Test/Build Signals
- mode/options: dg-do compile | dg-additional-options "-march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable --param vect-epilogues-nomask=0 -fno-signaling-nans"
- validation directives: { dg-final { scan-assembler-times {vfmin\.vv\s+v[0-9]+,v[0-9]+,v[0-9]+} 1 } }
