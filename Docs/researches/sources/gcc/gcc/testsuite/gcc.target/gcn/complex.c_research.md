# Research: sources/gcc/gcc/testsuite/gcc.target/gcn/complex.c

## Purpose
{ dg-do run }. In practice, `sources/gcc/gcc/testsuite/gcc.target/gcn/complex.c` is a runtime GCC testsuite case for the gcn target.

## Important APIs/Data Structures
- Defined functions: `cmulF, cmulFcheck, cmulD, cmulDcheck, cmul_conjF, cmul_conjFcheck, cmul_conjD, cmul_conjDcheck, addsubF, addsubFcheck, and 29 more`.
- Preprocessor macros that generate test surface area: `COUNT, MAX, ALIGNMENT`.
- Named data structures, enums, or aliases: `complexT, rF`.
- GCC attributes affecting ABI or code generation: `optimize("no-tree-vectorize"`.

## Control Flow
This testcase has executable control flow: entry starts in `main`, the program uses 39 explicit loop construct(s), and 20 conditional branch point(s). Helper functions compute reference results, invoke target-sensitive operations, and terminate through `abort()` or `__builtin_abort()` if any observation diverges.

## Dependencies
Included headers or sibling sources: `<stdlib.h>, <stdbool.h>`. Direct `dg-options`: `"-std=c99 -O3"`. Runtime validation depends on `abort`/`__builtin_abort` as the failure signal.

## Integration Points
The main integration point is the AMD GCN backend, especially vector lowering, libfunc selection, and SIMD builtins. For GCN files, vectorizer decisions and libfunc naming are part of the contract, not just raw instruction selection.

## Risks
Runtime oracle tests can fail after legitimate backend changes if edge conditions, vector widths, or calling convention details shift without updating the reference calculation. Large reduced reproducers are harder to maintain because small cleanup edits can accidentally remove the original optimization or reload trigger. Attribute-driven cases rely on both parsing and backend honoring the exact calling-convention or prologue semantics.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-std=c99 -O3"`.
- No `dg-final` directives are present; the success signal is a clean compile, assemble, or run according to `dg-do`.
