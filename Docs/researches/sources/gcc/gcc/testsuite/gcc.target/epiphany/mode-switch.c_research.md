# Research: sources/gcc/gcc/testsuite/gcc.target/epiphany/mode-switch.c

## Purpose
PR 60651. In practice, `sources/gcc/gcc/testsuite/gcc.target/epiphany/mode-switch.c` is a codegen GCC testsuite case for the epiphany target.

## Important APIs/Data Structures
- Defined functions: `misc_handler`.
- GCC attributes affecting ABI or code generation: `interrupt`.

## Control Flow
The source is organized as isolated helper bodies (misc_handler). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Direct `dg-options`: `"-O2"`.

## Integration Points
The main integration point is the Epiphany backend, especially interrupt attributes, prologue shaping, and instruction selection. Epiphany interrupt tests couple frontend attribute parsing with backend prologue/branch generation. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence. Attribute-driven cases rely on both parsing and backend honoring the exact calling-convention or prologue semantics.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2"`.
- `dg-final` and scan summary: 1 parsed final directive(s), 1 raw assembler scan(s), 0 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
