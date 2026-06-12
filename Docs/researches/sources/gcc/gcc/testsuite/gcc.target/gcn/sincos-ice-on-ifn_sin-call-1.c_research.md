# Research: sources/gcc/gcc/testsuite/gcc.target/gcn/sincos-ice-on-ifn_sin-call-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/gcn/sincos-ice-on-ifn_sin-call-1.c` is a target-builtin or intrinsic regression for gcn. It drives sincos ice on ifn sin call 1 through small helper functions so GCC has to lower the target-specific operation under none.

## Important APIs/Data Structures
- Defined functions: `foo`.
- Target-facing builtins, intrinsics, or helper entry points under test: `__builtin_sinf, __builtin_cosf`.

## Control Flow
The source is organized as isolated helper bodies (foo). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Included headers or sibling sources: `<math.h>`.

## Integration Points
The main integration point is the AMD GCN backend, especially vector lowering, libfunc selection, and SIMD builtins. For GCN files, vectorizer decisions and libfunc naming are part of the contract, not just raw instruction selection.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `compile`.
- No `dg-final` directives are present; the success signal is a clean compile, assemble, or run according to `dg-do`.
