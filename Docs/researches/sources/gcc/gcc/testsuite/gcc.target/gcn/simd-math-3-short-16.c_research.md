# Research: sources/gcc/gcc/testsuite/gcc.target/gcn/simd-math-3-short-16.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/gcn/simd-math-3-short-16.c` is a small harness around `simd-math-3.c`. Its job is to compile or run the shared implementation under gcn-specific options such as none, keeping the semantic check separate from the code-generation template.

## Important APIs/Data Structures
- Preprocessor macros that generate test surface area: `STYPE, UTYPE, N`.
- Local test companions included directly: `"simd-math-3.c"`.

## Control Flow
The file's own flow is intentionally thin: it includes `simd-math-3.c` and either forwards control into the companion's `main`/helpers or contributes just enough harness code to execute the shared logic. The real sequence of operations therefore lives in the included sibling, while this wrapper controls the mode (`run` vs `compile`).

## Dependencies
Included headers or sibling sources: `"simd-math-3.c"`.

## Integration Points
The main integration point is the AMD GCN backend, especially vector lowering, libfunc selection, and SIMD builtins. For GCN files, vectorizer decisions and libfunc naming are part of the contract, not just raw instruction selection. The wrapper also integrates with a sibling `.c` file that holds the shared implementation under test. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Wrapper files can hide drift if the included companion changes semantics while this harness remains trivially green.

## Test/Build Signals
- `dg-do`: `implicit compile`.
- `dg-final` and scan summary: 6 parsed final directive(s), 0 raw assembler scan(s), 6 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
