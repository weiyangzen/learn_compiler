# Research: sources/gcc/gcc/testsuite/gcc.target/gcn/cond_fminnm_1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/gcn/cond_fminnm_1.c` is a small harness around `cond_fmaxnm_1.c`. Its job is to compile or run the shared implementation under gcn-specific options such as "-O2 -ftree-vectorize -ffast-math -dp", keeping the semantic check separate from the code-generation template.

## Important APIs/Data Structures
- Preprocessor macros that generate test surface area: `FN`.
- Local test companions included directly: `"cond_fmaxnm_1.c"`.

## Control Flow
The file's own flow is intentionally thin: it includes `cond_fmaxnm_1.c` and either forwards control into the companion's `main`/helpers or contributes just enough harness code to execute the shared logic. The real sequence of operations therefore lives in the included sibling, while this wrapper controls the mode (`run` vs `compile`).

## Dependencies
Included headers or sibling sources: `"cond_fmaxnm_1.c"`. Direct `dg-options`: `"-O2 -ftree-vectorize -ffast-math -dp"`.

## Integration Points
The main integration point is the AMD GCN backend, especially vector lowering, libfunc selection, and SIMD builtins. For GCN files, vectorizer decisions and libfunc naming are part of the contract, not just raw instruction selection. The wrapper also integrates with a sibling `.c` file that holds the shared implementation under test. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Wrapper files can hide drift if the included companion changes semantics while this harness remains trivially green. Negative assembly scans are sensitive to harmless mnemonic aliases, peepholes, or pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -ftree-vectorize -ffast-math -dp"`.
- `dg-final` and scan summary: 3 parsed final directive(s), 1 raw assembler scan(s), 2 counted scan(s), 1 negative scan(s), 0 warning marker(s), and 0 error marker(s).
