# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/macro-4.c

## Purpose
This GCC testsuite file is a compile-time OpenMP diagnostic regression for `_Pragma'" } *` handling. It feeds carefully chosen directive forms into the front end and anchors expected parser or semantic failures with inline diagnostics so later OpenMP changes cannot silently relax or misplace them.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile. `dg-options` appears 1 time(s): dg-options "-fopenmp -Wunknown-pragmas". `dg-warning` appears 4 time(s): dg-warning "ignoring '#pragma omp _Pragma'"; dg-warning "-:ignoring '#pragma omp _Pragma'"; dg-warning "ignoring '#pragma omp serial'"; plus 1 more.
- OpenMP or transform trigger syntax: `#define omp_p _Pragma ("omp p") /* { dg-warning "ignoring '#pragma omp _Pragma'" } */`; `#pragma omp p /* { dg-warning "-:ignoring '#pragma omp _Pragma'" } */`; `#define omp_parallel _Pragma ("omp parallel") /* { dg-warning "ignoring '#pragma omp serial'" } */`; `#pragma omp parallel /* { dg-warning "-:ignoring '#pragma omp serial'" } */`.
- Defined functions: `foo`, `baz`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `void bar (void);`.
- Preprocessor surface: `p`; `omp_p`; `parallel`; `omp_parallel`.

## Control Flow
1. `foo` is a carrier for no explicit loop. The body carries `#pragma omp p /* { dg-warning "-:ignoring '#pragma omp _Pragma'" } */`. It calls `bar`.
2. `baz` is a carrier for no explicit loop. The body carries `#pragma omp parallel /* { dg-warning "-:ignoring '#pragma omp serial'" } */`. It calls `bar`.
3. There is no meaningful runtime path to execute; success is defined by diagnostics landing on the annotated lines during compilation.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.

## Integration Points
- The source integrates with DejaGnu through inline `dg-*` annotations, so statement ordering and line placement are part of the contract.
- Inside GCC, the file primarily exercises the OpenMP parser and semantic analyzer, and some variants continue into GIMPLE lowering where `GOMP` runtime calls or dump shapes become part of the oracle.
- File-scope macros, globals, and fixed-size arrays are part of the integration contract because they lock in constants, strides, and alias shapes used by loop analysis.

## Risks
- These tests are sensitive to diagnostic wording, source locations, and structured-block boundaries. Legitimate front-end refactors can fail them if messages move or are rephrased without coordinated updates.
- Clause legality in OpenMP often depends on exact loop-form invariants, declaration timing, and nesting rules, so seemingly harmless AST normalization changes can create false regressions or miss real ones.
- Because many files use globals or fixed arrays, accidental type or storage-class changes can alter aliasing, lifetime, and dependence assumptions used by the compiler analysis.

## Test/Build Signals
- Execution mode is declared inline: dg-do compile.
- Compiler flag signal: dg-options "-fopenmp -Wunknown-pragmas".
- The primary pass/fail signal is diagnostic matching on annotated lines, so line numbers and statement adjacency are part of the oracle.
