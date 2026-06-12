# Research: sources/gcc/gcc/testsuite/gcc.target/frv/fr550-builtins-2.c

## Purpose
Test prefetch support. In practice, `sources/gcc/gcc/testsuite/gcc.target/frv/fr550-builtins-2.c` is a intrinsic GCC testsuite case for the frv target.

## Important APIs/Data Structures
- Defined functions: `foo`.
- Target-facing builtins, intrinsics, or helper entry points under test: `__data_prefetch0`.

## Control Flow
The source is organized as isolated helper bodies (foo). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
The file depends almost entirely on the GCC testsuite driver and on the named backend being configured with the target features requested by the path and options.

## Integration Points
The main integration point is the FR-V backend, especially builtins, media/TLS lowering, and architectural special registers. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-final` and scan summary: 1 parsed final directive(s), 1 raw assembler scan(s), 0 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
