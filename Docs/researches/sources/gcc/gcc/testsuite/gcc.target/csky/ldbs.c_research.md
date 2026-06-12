# Research: sources/gcc/gcc/testsuite/gcc.target/csky/ldbs.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/csky/ldbs.c` is a compile-only csky backend regression for ldbs. It depends on DejaGnu directives and assembly scans to pin down C-SKY backend, especially FPV3 instruction selection and target-specific attributes under none.

## Important APIs/Data Structures
- Defined functions: `foo`.

## Control Flow
The source is organized as isolated helper bodies (foo). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Skip filters: `"ck801 does not support ld.bs" { csky-*-* } { "-mcpu=ck801" "-march=ck801" } { "" }`.

## Integration Points
The main integration point is the C-SKY backend, especially FPV3 instruction selection and target-specific attributes. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-skip-if`: `"ck801 does not support ld.bs" { csky-*-* } { "-mcpu=ck801" "-march=ck801" } { "" }`.
- `dg-final` and scan summary: 1 parsed final directive(s), 1 raw assembler scan(s), 0 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
