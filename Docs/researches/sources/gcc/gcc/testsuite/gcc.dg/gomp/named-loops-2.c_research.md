# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/named-loops-2.c

## Purpose
This GCC testsuite file is a compile-time OpenMP diagnostic regression for `parallel for` handling. It feeds carefully chosen directive forms into the front end and anchors expected parser or semantic failures with inline diagnostics so later OpenMP changes cannot silently relax or misplace them.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile. `dg-options` appears 1 time(s): dg-options "-std=c2y -fopenmp". `dg-error` appears 6 time(s): dg-error "'continue' statement operand 'label1' does not refer to a named loop"; dg-error "'continue' statement operand 'label1' does not refer to a named loop; did you mean 'label2'\\\?"; dg-error "'continue' statement operand 'label1' does not refer to a named loop"; plus 3 more.
- OpenMP or transform trigger syntax: `#pragma omp parallel for`; `#pragma omp parallel for collapse(2)`.
- Defined functions: `foo`, `bar`, `baz`, `qux`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.

## Control Flow
1. `foo` is a carrier for 2 `for` loop(s). The body carries `#pragma omp parallel for`.
2. `bar` is a carrier for 2 `for` loop(s). It calls `directive`.
3. `baz` is a carrier for 3 `for` loop(s). The body carries `#pragma omp parallel for collapse(2)`.
4. `qux` is a carrier for 3 `for` loop(s). It calls `directive`; `collapse`.
5. There is no meaningful runtime path to execute; success is defined by diagnostics landing on the annotated lines during compilation.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.

## Integration Points
- The source integrates with DejaGnu through inline `dg-*` annotations, so statement ordering and line placement are part of the contract.
- Inside GCC, the file primarily exercises the OpenMP parser and semantic analyzer, and some variants continue into GIMPLE lowering where `GOMP` runtime calls or dump shapes become part of the oracle.

## Risks
- These tests are sensitive to diagnostic wording, source locations, and structured-block boundaries. Legitimate front-end refactors can fail them if messages move or are rephrased without coordinated updates.
- Clause legality in OpenMP often depends on exact loop-form invariants, declaration timing, and nesting rules, so seemingly harmless AST normalization changes can create false regressions or miss real ones.

## Test/Build Signals
- Execution mode is declared inline: dg-do compile.
- Compiler flag signal: dg-options "-std=c2y -fopenmp".
- The primary pass/fail signal is diagnostic matching on annotated lines, so line numbers and statement adjacency are part of the oracle.
