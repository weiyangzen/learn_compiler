# Research: sources/gcc/gcc/testsuite/gcc.target/gcn/simd-math-5-short-run-16.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/gcn/simd-math-5-short-run-16.c` is a small harness around `simd-math-5-short-16.c`. Its job is to compile or run the shared implementation under gcn-specific options such as none, keeping the semantic check separate from the code-generation template.

## Important APIs/Data Structures
- Local test companions included directly: `"simd-math-5-short-16.c"`.

## Control Flow
The file's own flow is intentionally thin: it includes `simd-math-5-short-16.c` and either forwards control into the companion's `main`/helpers or contributes just enough harness code to execute the shared logic. The real sequence of operations therefore lives in the included sibling, while this wrapper controls the mode (`run` vs `compile`).

## Dependencies
Included headers or sibling sources: `"simd-math-5-short-16.c"`.

## Integration Points
The main integration point is the AMD GCN backend, especially vector lowering, libfunc selection, and SIMD builtins. For GCN files, vectorizer decisions and libfunc naming are part of the contract, not just raw instruction selection. The wrapper also integrates with a sibling `.c` file that holds the shared implementation under test.

## Risks
Wrapper files can hide drift if the included companion changes semantics while this harness remains trivially green.

## Test/Build Signals
- `dg-do`: `run`.
- No `dg-final` directives are present; the success signal is a clean compile, assemble, or run according to `dg-do`.
