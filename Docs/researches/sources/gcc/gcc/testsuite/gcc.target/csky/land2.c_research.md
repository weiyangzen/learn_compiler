# Research: sources/gcc/gcc/testsuite/gcc.target/csky/land2.c

## Purpose
Test special code generation patterns for bit operators. In practice, `sources/gcc/gcc/testsuite/gcc.target/csky/land2.c` is a codegen GCC testsuite case for the csky target.

## Important APIs/Data Structures
- Defined functions: `land2`.

## Control Flow
The source is organized as isolated helper bodies (land2). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
The file depends almost entirely on the GCC testsuite driver and on the named backend being configured with the target features requested by the path and options.

## Integration Points
The main integration point is the C-SKY backend, especially FPV3 instruction selection and target-specific attributes. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-final` and scan summary: 1 parsed final directive(s), 1 raw assembler scan(s), 0 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
