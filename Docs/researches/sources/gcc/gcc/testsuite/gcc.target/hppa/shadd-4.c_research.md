# Research: sources/gcc/gcc/testsuite/gcc.target/hppa/shadd-4.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/hppa/shadd-4.c` is a compile-only hppa backend regression for shadd 4. It depends on DejaGnu directives and assembly scans to pin down HPPA backend, especially shift-add combines and register/mode arithmetic under "-O2".

## Important APIs/Data Structures
- Defined functions: `oof`.

## Control Flow
The source is organized as isolated helper bodies (oof). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Direct `dg-options`: `"-O2"`.

## Integration Points
The main integration point is the HPPA backend, especially shift-add combines and register/mode arithmetic. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2"`.
- `dg-final` and scan summary: 1 parsed final directive(s), 0 raw assembler scan(s), 1 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
