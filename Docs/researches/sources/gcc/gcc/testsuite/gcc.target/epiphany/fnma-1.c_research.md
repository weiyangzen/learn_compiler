# Research: sources/gcc/gcc/testsuite/gcc.target/epiphany/fnma-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/epiphany/fnma-1.c` is a compile-only epiphany backend regression for fnma 1. It depends on DejaGnu directives and assembly scans to pin down Epiphany backend, especially interrupt attributes, prologue shaping, and instruction selection under "-O2".

## Important APIs/Data Structures
- Defined functions: `f`.

## Control Flow
The source is organized as isolated helper bodies (f). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Direct `dg-options`: `"-O2"`.

## Integration Points
The main integration point is the Epiphany backend, especially interrupt attributes, prologue shaping, and instruction selection. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2"`.
- `dg-final` and scan summary: 1 parsed final directive(s), 0 raw assembler scan(s), 1 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
