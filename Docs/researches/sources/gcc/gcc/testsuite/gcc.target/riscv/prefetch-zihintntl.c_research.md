# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/prefetch-zihintntl.c

## Purpose
Tests lowering of `__builtin_prefetch` under a RISC-V extension-specific code-generation configuration and checks that the emitted instruction form matches the intended extension semantics.

## Important APIs/Data Structures
Key symbols: foo, __builtin_prefetch.
Builtins under test: __builtin_prefetch.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks; each helper function exists only to force a particular prefetch address or locality encoding; primary entry points in this file are foo.

## Dependencies
- DejaGnu directives: dg-options "-march=rv64gc_zicbop_zihintntl -mabi=lp64".

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.
- prefetch tests assume stable address-offset folding and extension-specific mnemonic selection.

## Test/Build Signals
- mode/options: dg-options "-march=rv64gc_zicbop_zihintntl -mabi=lp64"
- validation directives: { dg-final { scan-assembler-times "ntl.all" 2 } } ; { dg-final { scan-assembler-times "ntl.pall" 2 } } ; { dg-final { scan-assembler-times "ntl.p1" 2 } } ; { dg-final { scan-assembler-times "prefetch.r" 4 } } ; { dg-final { scan-assembler-times "prefetch.w" 4 } }
