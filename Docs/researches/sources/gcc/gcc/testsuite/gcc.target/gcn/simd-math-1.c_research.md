# Research: sources/gcc/gcc/testsuite/gcc.target/gcn/simd-math-1.c

## Purpose
Check that calls to the vectorized math functions are actually emitted. In practice, `sources/gcc/gcc/testsuite/gcc.target/gcn/simd-math-1.c` is a intrinsic GCC testsuite case for the gcn target.

## Important APIs/Data Structures
- Defined functions: `null_printf, deviation_float, deviation_double, main`.
- Preprocessor macros that generate test surface area: `VERBOSE, EARLY_EXIT, PRINTF, N, EPSILON_float, EPSILON_double, TEST_FUN, TEST_FUN2`.
- Target-facing builtins, intrinsics, or helper entry points under test: `__builtin_fabs`.
- GCC attributes affecting ABI or code generation: `optimize("no-tree-vectorize", optimize("no-unsafe-math-optimizations"`.

## Control Flow
The source is organized as isolated helper bodies (null_printf, deviation_float, deviation_double, main). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Included headers or sibling sources: `<math.h>, <stdlib.h>, <stdio.h>`. Direct `dg-options`: `"-O2 -ftree-vectorize -fno-math-errno -mstack-size=3000000 -fdump-tree-vect"`.

## Integration Points
The main integration point is the AMD GCN backend, especially vector lowering, libfunc selection, and SIMD builtins. For GCN files, vectorizer decisions and libfunc naming are part of the contract, not just raw instruction selection.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence. Large reduced reproducers are harder to maintain because small cleanup edits can accidentally remove the original optimization or reload trigger. Attribute-driven cases rely on both parsing and backend honoring the exact calling-convention or prologue semantics.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -ftree-vectorize -fno-math-errno -mstack-size=3000000 -fdump-tree-vect"`.
- `dg-final` and scan summary: 62 parsed final directive(s), 0 raw assembler scan(s), 0 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
