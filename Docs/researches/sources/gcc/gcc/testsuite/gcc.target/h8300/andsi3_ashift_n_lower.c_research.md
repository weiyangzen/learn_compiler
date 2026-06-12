# Research: sources/gcc/gcc/testsuite/gcc.target/h8300/andsi3_ashift_n_lower.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/h8300/andsi3_ashift_n_lower.c` is a compile-only h8300 backend regression for andsi3 ashift n lower. It depends on DejaGnu directives and assembly scans to pin down H8/300 backend, especially combine opportunities, condition-code reuse, and inline-asm interactions under "-mh -O2 -fomit-frame-pointer".

## Important APIs/Data Structures
- Defined functions: `foo`.

## Control Flow
The source is organized as isolated helper bodies (foo). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Direct `dg-options`: `"-mh -O2 -fomit-frame-pointer"`.

## Integration Points
The main integration point is the H8/300 backend, especially combine opportunities, condition-code reuse, and inline-asm interactions. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mh -O2 -fomit-frame-pointer"`.
- `dg-final` and scan summary: 1 parsed final directive(s), 0 raw assembler scan(s), 1 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
