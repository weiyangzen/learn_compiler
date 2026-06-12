# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/round_64.c

## Purpose
Validates rounding builtin expansion and, for the wrapper case, that RISC-V emits direct conversion instructions instead of libcalls for supported rounding modes.

## Important APIs/Data Structures
The file mostly relies on a tiny standalone function set plus embedded DejaGnu directives rather than reusable APIs.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks.

## Dependencies
- local/system includes: round.c.
- DejaGnu directives: dg-require-effective-target glibc; dg-options "-march=rv64gc -mabi=lp64d -fno-math-errno -funsafe-math-optimizations -fno-inline".

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.
- reuses neighboring testsuite helpers: round.c.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.

## Test/Build Signals
- mode/options: dg-require-effective-target glibc | dg-options "-march=rv64gc -mabi=lp64d -fno-math-errno -funsafe-math-optimizations -fno-inline"
- validation directives: { dg-final { scan-assembler-times {\mfcvt.w.s} 10 } } ; { dg-final { scan-assembler-times {\mfcvt.s.w} 5 } } ; { dg-final { scan-assembler-times {\mfcvt.l.d} 10 } } ; { dg-final { scan-assembler-times {\mfcvt.d.l} 45 } } ; { dg-final { scan-assembler-times {\mfcvt.w.d} 5 } } ; { dg-final { scan-assembler-times {,rup} 6 } } ; { dg-final { scan-assembler-times {,rmm} 6 } } ; { dg-final { scan-assembler-times {,rdn} 6 } }
