# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-ffs-1.c

## Purpose
Testsuite role: `compile`. It ensures the compiler treats `ffs`/`ffsll` as builtins and avoids emitting an out-of-line `ffs` call at `-O2`.

## Important APIs/Data Structures
Defined functions: ffsll. Harness directives present: dg-do, dg-options, dg-final.

## Control Flow
Defined functions: ffsll. Control-flow keywords seen: if=1, else=1, return=2.

## Dependencies
Harness dependencies: dg-options=-O2.

## Integration Points
The file participates in the `gcc.dg` DejaGnu harness and validates a narrow builtin-related compiler path.

## Risks
Dump- or assembler-based checks are fragile against harmless optimization pipeline wording changes.

## Test/Build Signals
Primary mode: compile. Key options: -O2. Final checks: scan-assembler-not "\nffs\n|\nffs\[^a-zA-Z0-9_\]|\[^a-zA-Z0-9_\]ffs\n".
