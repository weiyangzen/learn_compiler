# Research: sources/gcc/gcc/testsuite/gcc.target/gcn/addr-space-convert-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/gcn/addr-space-convert-1.c` is a compile-only gcn backend regression for addr space convert 1. It depends on DejaGnu directives and assembly scans to pin down AMD GCN backend, especially vector lowering, libfunc selection, and SIMD builtins under "-O -Wall".

## Important APIs/Data Structures
- Defined functions: `convert_lds_addr`.

## Control Flow
The source is organized as isolated helper bodies (convert_lds_addr). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Direct `dg-options`: `"-O -Wall"`.

## Integration Points
The main integration point is the AMD GCN backend, especially vector lowering, libfunc selection, and SIMD builtins. For GCN files, vectorizer decisions and libfunc naming are part of the contract, not just raw instruction selection. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O -Wall"`.
- `dg-final` and scan summary: 1 parsed final directive(s), 1 raw assembler scan(s), 0 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
