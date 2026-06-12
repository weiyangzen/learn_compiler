# Research: sources/gcc/gcc/testsuite/gcc.target/gcn/unsafe-math-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/gcn/unsafe-math-1.c` is a target-builtin or intrinsic regression for gcn. It drives unsafe math 1 through small helper functions so GCC has to lower the target-specific operation under "-O0 -ffast-math".

## Important APIs/Data Structures
- Defined functions: `main`.
- Target-facing builtins, intrinsics, or helper entry points under test: `__builtin_exp2f, __builtin_log2f`.

## Control Flow
The source is organized as isolated helper bodies (main). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Direct `dg-options`: `"-O0 -ffast-math"`.

## Integration Points
The main integration point is the AMD GCN backend, especially vector lowering, libfunc selection, and SIMD builtins. For GCN files, vectorizer decisions and libfunc naming are part of the contract, not just raw instruction selection.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `link`.
- `dg-options`: `"-O0 -ffast-math"`.
- No `dg-final` directives are present; the success signal is a clean compile, assemble, or run according to `dg-do`.
