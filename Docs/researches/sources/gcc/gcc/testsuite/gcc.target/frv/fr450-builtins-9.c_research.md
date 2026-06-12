# Research: sources/gcc/gcc/testsuite/gcc.target/frv/fr450-builtins-9.c

## Purpose
Test a situation in which an M6 instruction (mdcutssi) and M4 instruction (mqmulhu) can be issued together. In practice, `sources/gcc/gcc/testsuite/gcc.target/frv/fr450-builtins-9.c` is a intrinsic GCC testsuite case for the frv target.

## Important APIs/Data Structures
- Defined functions: `main`.
- Target-facing builtins, intrinsics, or helper entry points under test: `__MQMULHU, __MDCUTSSI`.

## Control Flow
The source is organized as isolated helper bodies (main). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Direct `dg-options`: `"-O2 -mcpu=fr450"`. Runtime validation depends on `abort`/`__builtin_abort` as the failure signal.

## Integration Points
The main integration point is the FR-V backend, especially builtins, media/TLS lowering, and architectural special registers. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mcpu=fr450"`.
- `dg-final` and scan summary: 1 parsed final directive(s), 1 raw assembler scan(s), 0 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
