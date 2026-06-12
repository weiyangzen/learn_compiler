# Research: sources/gcc/gcc/testsuite/gcc.target/h8300/pragma-isr2.c

## Purpose
Check whether rte is generated only for an ISR. In practice, `sources/gcc/gcc/testsuite/gcc.target/h8300/pragma-isr2.c` is a codegen GCC testsuite case for the h8300 target.

## Important APIs/Data Structures
- Defined functions: `isr, delay, main`.

## Control Flow
The source is organized as isolated helper bodies (isr, delay, main). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Direct `dg-options`: `"-O"`.

## Integration Points
The main integration point is the H8/300 backend, especially combine opportunities, condition-code reuse, and inline-asm interactions. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `compile { target h8300-*-* }`.
- `dg-options`: `"-O"`.
- `dg-final` and scan summary: 1 parsed final directive(s), 0 raw assembler scan(s), 1 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
