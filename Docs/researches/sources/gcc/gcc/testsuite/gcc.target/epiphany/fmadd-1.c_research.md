# Research: sources/gcc/gcc/testsuite/gcc.target/epiphany/fmadd-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/epiphany/fmadd-1.c` is a target-builtin or intrinsic regression for epiphany. It drives fmadd 1 through small helper functions so GCC has to lower the target-specific operation under "-O2".

## Important APIs/Data Structures
- Defined functions: `f1, f2`.
- Target-facing builtins, intrinsics, or helper entry points under test: `__builtin_epiphany_fmadd`.

## Control Flow
The source is organized as isolated helper bodies (f1, f2). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Included headers or sibling sources: `<epiphany_intrinsics.h>`. Direct `dg-options`: `"-O2"`.

## Integration Points
The main integration point is the Epiphany backend, especially interrupt attributes, prologue shaping, and instruction selection. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2"`.
- `dg-final` and scan summary: 1 parsed final directive(s), 0 raw assembler scan(s), 1 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
