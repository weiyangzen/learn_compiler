# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/read-thread-pointer.c

## Purpose
Acts as a focused GCC testsuite regression for a RISC-V target-specific compiler behavior described by the file name and embedded directives.

## Important APIs/Data Structures
Key symbols: __builtin_thread_pointer.
Builtins under test: __builtin_thread_pointer.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks.

## Dependencies
- DejaGnu directives: dg-do compile; dg-require-effective-target tls_native.

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.

## Risks
- the reduced reproducer is intentionally narrow, so unrelated backend heuristic shifts can still affect the expected code shape.

## Test/Build Signals
- mode/options: dg-do compile | dg-require-effective-target tls_native
- validation directives: { dg-final { scan-assembler "mv\[ \t\]*\[at\]\[0-9\]+,tp" } }
