# Research: sources/gcc/gcc/testsuite/gcc.target/gcn/math-builtins-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/gcn/math-builtins-1.c` is a target-builtin or intrinsic regression for gcn. It drives math builtins 1 through small helper functions so GCC has to lower the target-specific operation under "-O1".

## Important APIs/Data Structures
- Defined functions: `f, g`.
- Named data structures, enums, or aliases: `_x`.
- Target-facing builtins, intrinsics, or helper entry points under test: `__builtin_gcn_fabsvf, __builtin_gcn_floorvf, __builtin_gcn_frexpvf_mant, __builtin_gcn_frexpvf_exp, __builtin_gcn_ldexpvf, __builtin_gcn_fabsv, __builtin_gcn_floorv, __builtin_gcn_frexpv_mant, __builtin_gcn_frexpv_exp, __builtin_gcn_ldexpv`.

## Control Flow
The source is organized as isolated helper bodies (f, g). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Direct `dg-options`: `"-O1"`.

## Integration Points
The main integration point is the AMD GCN backend, especially vector lowering, libfunc selection, and SIMD builtins. For GCN files, vectorizer decisions and libfunc naming are part of the contract, not just raw instruction selection. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O1"`.
- `dg-final` and scan summary: 10 parsed final directive(s), 10 raw assembler scan(s), 0 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
