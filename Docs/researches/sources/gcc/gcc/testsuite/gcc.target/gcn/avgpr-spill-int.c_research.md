# Research: sources/gcc/gcc/testsuite/gcc.target/gcn/avgpr-spill-int.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/gcn/avgpr-spill-int.c` is a compile-only gcn backend regression for avgpr spill int. It depends on DejaGnu directives and assembly scans to pin down AMD GCN backend, especially vector lowering, libfunc selection, and SIMD builtins under none.

## Important APIs/Data Structures
- Defined functions: `f`.
- Preprocessor macros that generate test surface area: `TYPE`.

## Control Flow
The source is organized as isolated helper bodies (f). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
The file depends almost entirely on the GCC testsuite driver and on the named backend being configured with the target features requested by the path and options.

## Integration Points
The main integration point is the AMD GCN backend, especially vector lowering, libfunc selection, and SIMD builtins. For GCN files, vectorizer decisions and libfunc naming are part of the contract, not just raw instruction selection. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-final` and scan summary: 1 parsed final directive(s), 1 raw assembler scan(s), 0 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
