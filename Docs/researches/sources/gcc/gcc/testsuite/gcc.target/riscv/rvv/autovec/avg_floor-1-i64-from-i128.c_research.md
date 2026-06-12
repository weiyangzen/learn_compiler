# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/avg_floor-1-i64-from-i128.c

## Purpose
Compile-time RVV autovectorization regression that encodes a specific loop idiom and scans assembly for the expected vector instruction sequence.

## Important APIs/Data Structures
Key symbols: NT, WT.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks.

## Dependencies
- local/system includes: avg.h.
- DejaGnu directives: dg-do compile; dg-options "-march=rv64gcv -mabi=lp64d".

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.
- reuses neighboring testsuite helpers: avg.h.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.
- autovectorization coverage depends on optimization heuristics, RVV cost model choices, and vector-length configuration flags.

## Test/Build Signals
- mode/options: dg-do compile | dg-options "-march=rv64gcv -mabi=lp64d"
- validation directives: { dg-final { scan-assembler-times {csrwi\s*vxrm,\s*2} 1 } } ; { dg-final { scan-assembler-times {vaadd.vv} 1 } }
