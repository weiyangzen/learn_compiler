# Research: sources/gcc/gcc/testsuite/gcc.target/csky/naked.c

## Purpose
Check that there is no prologue/epilogue code emitted for a function with the naked attribute. Without the attribute, this function would push/pop lr. In practice, `sources/gcc/gcc/testsuite/gcc.target/csky/naked.c` is a codegen GCC testsuite case for the csky target.

## Important APIs/Data Structures
- Defined functions: `f`.
- GCC attributes affecting ABI or code generation: `naked`.

## Control Flow
The source is organized as isolated helper bodies (f). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
The file depends almost entirely on the GCC testsuite driver and on the named backend being configured with the target features requested by the path and options.

## Integration Points
The main integration point is the C-SKY backend, especially FPV3 instruction selection and target-specific attributes. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence. Negative assembly scans are sensitive to harmless mnemonic aliases, peepholes, or pretty-printing changes. Attribute-driven cases rely on both parsing and backend honoring the exact calling-convention or prologue semantics.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-final` and scan summary: 2 parsed final directive(s), 0 raw assembler scan(s), 0 counted scan(s), 2 negative scan(s), 0 warning marker(s), and 0 error marker(s).
