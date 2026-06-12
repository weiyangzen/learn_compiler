# Research: sources/gcc/gcc/testsuite/gcc.target/gcn/simd-math-2.c

## Purpose
Check that the SIMD versions of math routines give the same (or sufficiently close) results as their scalar equivalents. In practice, `sources/gcc/gcc/testsuite/gcc.target/gcn/simd-math-2.c` is a wrapper GCC testsuite case for the gcn target.

## Important APIs/Data Structures
- Local test companions included directly: `"simd-math-1.c"`.

## Control Flow
The file's own flow is intentionally thin: it includes `simd-math-1.c` and either forwards control into the companion's `main`/helpers or contributes just enough harness code to execute the shared logic. The real sequence of operations therefore lives in the included sibling, while this wrapper controls the mode (`run` vs `compile`).

## Dependencies
Included headers or sibling sources: `"simd-math-1.c"`. Direct `dg-options`: `"-O2 -ftree-vectorize -fno-math-errno"`.

## Integration Points
The main integration point is the AMD GCN backend, especially vector lowering, libfunc selection, and SIMD builtins. For GCN files, vectorizer decisions and libfunc naming are part of the contract, not just raw instruction selection. The wrapper also integrates with a sibling `.c` file that holds the shared implementation under test.

## Risks
Wrapper files can hide drift if the included companion changes semantics while this harness remains trivially green.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-O2 -ftree-vectorize -fno-math-errno"`.
- No `dg-final` directives are present; the success signal is a clean compile, assemble, or run according to `dg-do`.
