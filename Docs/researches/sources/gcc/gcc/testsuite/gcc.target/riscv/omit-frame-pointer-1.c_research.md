# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/omit-frame-pointer-1.c

## Purpose
Validates RISC-V frame-pointer omission or preservation policy by compiling shared helper code under a specific option mix and scanning the generated prologue/epilogue assembly.

## Important APIs/Data Structures
The file mostly relies on a tiny standalone function set plus embedded DejaGnu directives rather than reusable APIs.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks.

## Dependencies
- local/system includes: omit-frame-pointer-test.c.
- DejaGnu directives: dg-do compile; dg-options "-march=rv64gc -mabi=lp64 -O2 -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer -fno-inline".

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.
- reuses neighboring testsuite helpers: omit-frame-pointer-test.c.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.

## Test/Build Signals
- mode/options: dg-do compile | dg-options "-march=rv64gc -mabi=lp64 -O2 -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer -fno-inline"
- validation directives: { dg-final { scan-assembler-times "sd\tra,\[0-9\]+\\(sp\\)" 2 } } ; { dg-final { scan-assembler-times "sd\ts0,\[0-9\]+\\(sp\\)" 2 } }
