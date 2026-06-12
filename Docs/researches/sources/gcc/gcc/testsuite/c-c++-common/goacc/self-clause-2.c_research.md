# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/self-clause-2.c

## Purpose
The same, but with implicit 'true' condition-argument. It validates lowering or tree-dump shape rather than only parse success. The main directive surface is acc parallel, acc kernels, acc serial. Key clauses under test include copy, self.

## Important APIs/Data Structures
Top-level functions: `f()`, `g()`. Directive/API surface: `#pragma acc parallel`, `#pragma acc kernels`, `#pragma acc serial`. Important clause/data-shape coverage: `copy`, `self`.

## Control Flow
The file is organized as 2 helper/test functions (`f`, `g`), usually one per variant or regression scenario.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering; OpenACC-to-OpenMP/tree-dump passes; dump passes: gimple, omp_oacc_kernels_decompose. Cross-file references noted in comments: 'if-clause-2.c'..

## Integration Points
This test integrates with the DejaGnu harness through `dg-final` dump assertions, so it is coupled to GCC internal IR spelling and pass scheduling as well as front-end acceptance. The expected lowered form is the OpenACC-as-OpenMP target representation (`oacc_parallel`, `oacc_kernels`, `oacc_serial`, or related forms), which makes this file a regression guard for the lowering bridge. Data clauses in these tests connect clause parsing to map-kind selection, struct-component bookkeeping, or device-resident symbol handling in later lowering passes.

## Risks
Dump-based assertions are sensitive to IR formatting, pass renaming, and small lowering refactors that do not change user-visible behavior.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-fdump-tree-gimple" }; { dg-additional-options "--param=openacc-kernels=decompose" }; { dg-additional-options "-fdump-tree-omp_oacc_kernels_decompose" }. Directive expectation mix: `dg-final` x10. Representative signals: `{ dg-additional-options "-fdump-tree-gimple" }` | `{ dg-additional-options "--param=openacc-kernels=decompose" }` | `{ dg-additional-options "-fdump-tree-omp_oacc_kernels_decompose" }` | `{ dg-final { scan-tree-dump-times {(?n)#pragma omp target oacc_parallel map\(tofrom:c \[len: [0-9]+\]\) self\(_[0-9]+\)$} 1 "gimple" } }`. Dump verification count: 10 `dg-final` assertion(s).
