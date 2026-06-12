# Research: sources/gcc/gcc/testsuite/gcc.target/csky/fnargs-2.c

## Purpose
This target-specific regression test exists to check that varargs passed partially in registers and partially on the stack works. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Defined functions/entry points: `f, main`.
- Declared tagged types: `struct s`.
- Included dependencies: `<stdlib.h>, <string.h>, <stdarg.h>`.
- Harness mode: `run` with options `none`.

## Control Flow
Execution enters `main`, initializes the target-specific values or builtin operands, evaluates the operation under test, and calls `abort()` on any mismatch before returning success. Auxiliary flow stays local to `f, main`.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `csky` target backend selected by the path. Local/source dependencies visible in the file are <stdlib.h>, <string.h>, <stdarg.h>. Most semantic weight is carried by locally declared scalar/vector aliases and struct/enum types rather than by external libraries.

## Integration Points
The case integrates with the C-SKY backend, cpu/fpu option parsing, and dg-final scans that lock in backend instruction selection.

## Risks
C-SKY cases are sensitive to selected core/FPU features, hard-vs-soft float ABI, and exact opcode naming in assembly output. Runtime checks are narrow and constant-driven, so they may miss nearby corner cases even when this specific path stays green.

## Test/Build Signals
DejaGnu requests `run`. At runtime, explicit `abort()` calls mark semantic regressions.
