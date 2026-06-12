# Research: sources/gcc/gcc/testsuite/gcc.target/epiphany/btst-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/epiphany/btst-1.c` is a compile-only epiphany backend regression for btst 1. It depends on DejaGnu directives and assembly scans to pin down Epiphany backend, especially interrupt attributes, prologue shaping, and instruction selection under "-O2 -fno-common".

## Important APIs/Data Structures
- Defined functions: `tst`.

## Control Flow
The source is organized as isolated helper bodies (tst). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Direct `dg-options`: `"-O2 -fno-common"`.

## Integration Points
The main integration point is the Epiphany backend, especially interrupt attributes, prologue shaping, and instruction selection. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence. Negative assembly scans are sensitive to harmless mnemonic aliases, peepholes, or pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -fno-common"`.
- `dg-final` and scan summary: 3 parsed final directive(s), 1 raw assembler scan(s), 0 counted scan(s), 2 negative scan(s), 0 warning marker(s), and 0 error marker(s).
