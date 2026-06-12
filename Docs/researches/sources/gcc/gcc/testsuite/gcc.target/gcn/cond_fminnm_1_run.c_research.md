# Research: sources/gcc/gcc/testsuite/gcc.target/gcn/cond_fminnm_1_run.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/gcn/cond_fminnm_1_run.c` is a small harness around `cond_fmaxnm_1_run.c`. Its job is to compile or run the shared implementation under gcn-specific options such as "-O2 -ftree-vectorize -ffast-math", keeping the semantic check separate from the code-generation template.

## Important APIs/Data Structures
- Preprocessor macros that generate test surface area: `FN`.
- Local test companions included directly: `"cond_fmaxnm_1_run.c"`.

## Control Flow
The file's own flow is intentionally thin: it includes `cond_fmaxnm_1_run.c` and either forwards control into the companion's `main`/helpers or contributes just enough harness code to execute the shared logic. The real sequence of operations therefore lives in the included sibling, while this wrapper controls the mode (`run` vs `compile`).

## Dependencies
Included headers or sibling sources: `"cond_fmaxnm_1_run.c"`. Direct `dg-options`: `"-O2 -ftree-vectorize -ffast-math"`.

## Integration Points
The main integration point is the AMD GCN backend, especially vector lowering, libfunc selection, and SIMD builtins. For GCN files, vectorizer decisions and libfunc naming are part of the contract, not just raw instruction selection. The wrapper also integrates with a sibling `.c` file that holds the shared implementation under test.

## Risks
Wrapper files can hide drift if the included companion changes semantics while this harness remains trivially green.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-O2 -ftree-vectorize -ffast-math"`.
- No `dg-final` directives are present; the success signal is a clean compile, assemble, or run according to `dg-do`.
