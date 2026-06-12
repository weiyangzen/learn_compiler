# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/requires-1.c

## Purpose
This GCC testsuite file is a compile-time OpenMP diagnostic regression for `requires unified_address` handling. It feeds carefully chosen directive forms into the front end and anchors expected parser or semantic failures with inline diagnostics so later OpenMP changes cannot silently relax or misplace them.

## Important APIs/Data Structures
- Testsuite contract: `dg-error` appears 8 time(s): dg-error "may only be used at file scope"; dg-error "may only be used at file scope"; dg-error "may only be used at file scope"; plus 5 more.
- OpenMP or transform trigger syntax: `#pragma omp requires unified_address /* { dg-error "may only be used at file scope" } */`; `#pragma omp requires unified_shared_memory /* { dg-error "may only be used at file scope" } */`; `#pragma omp requires unified_shared_memory unified_address /* { dg-error "may only be used at file scope" } */`; `#pragma omp requires dynamic_allocators,reverse_offload /* { dg-error "may only be used at file scope" } */`; plus 4 more pragma sites.
- Defined functions: `foo`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `int i;`; `int s;`; `};`.

## Control Flow
1. `foo` is a carrier for no explicit loop. The body carries `#pragma omp requires unified_address /* { dg-error "may only be used at file scope" } */`; `#pragma omp requires unified_shared_memory /* { dg-error "may only be used at file scope" } */`; `#pragma omp requires unified_shared_memory unified_address /* { dg-error "may only be used at file scope" } */`.
2. There is no meaningful runtime path to execute; success is defined by diagnostics landing on the annotated lines during compilation.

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
- No explicit `dg-do` appears in the file body, so surrounding testsuite defaults determine whether the case is compile-only or executable.
- The primary pass/fail signal is diagnostic matching on annotated lines, so line numbers and statement adjacency are part of the oracle.
