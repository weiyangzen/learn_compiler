# Research: sources/gcc/gcc/testsuite/gcc.target/frv/all-tls-global-dynamic.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/frv/all-tls-global-dynamic.c` is an FR-V TLS-model code-generation test for all tls global dynamic. It verifies that GCC picks the expected thread-local access sequence under "-ftls-model=global-dynamic -fpic -mfdpic -mno-inline-plt".

## Important APIs/Data Structures
- Defined functions: `foo`.

## Control Flow
The source is organized as isolated helper bodies (foo). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Direct `dg-options`: `"-ftls-model=global-dynamic -fpic -mfdpic -mno-inline-plt"`.

## Integration Points
The main integration point is the FR-V backend, especially builtins, media/TLS lowering, and architectural special registers. These TLS cases also tie into assembler relocation syntax because the final checks look for model-specific relocation names. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-ftls-model=global-dynamic -fpic -mfdpic -mno-inline-plt"`.
- `dg-final` and scan summary: 1 parsed final directive(s), 1 raw assembler scan(s), 0 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
