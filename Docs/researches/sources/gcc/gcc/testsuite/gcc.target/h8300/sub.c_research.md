# Research: sources/gcc/gcc/testsuite/gcc.target/h8300/sub.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/h8300/sub.c` is a compile-only h8300 backend regression for sub. It depends on DejaGnu directives and assembly scans to pin down H8/300 backend, especially combine opportunities, condition-code reuse, and inline-asm interactions under "-mh -mint32 -O2".

## Important APIs/Data Structures
- Preprocessor macros that generate test surface area: `SUB, SUBC, SUBNC`.
- Named data structures, enums, or aliases: `uchar, schar, ushort, ulong`.

## Control Flow
Most of the interesting flow is macro-generated. GCC expands the templates into many similarly structured helpers, and the testsuite inspects the resulting assembly, diagnostics, or optimizer choices.

## Dependencies
Direct `dg-options`: `"-mh -mint32 -O2"`. Runtime validation depends on `abort`/`__builtin_abort` as the failure signal.

## Integration Points
The main integration point is the H8/300 backend, especially combine opportunities, condition-code reuse, and inline-asm interactions. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence. Negative assembly scans are sensitive to harmless mnemonic aliases, peepholes, or pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mh -mint32 -O2"`.
- `dg-final` and scan summary: 1 parsed final directive(s), 0 raw assembler scan(s), 0 counted scan(s), 1 negative scan(s), 0 warning marker(s), and 0 error marker(s).
