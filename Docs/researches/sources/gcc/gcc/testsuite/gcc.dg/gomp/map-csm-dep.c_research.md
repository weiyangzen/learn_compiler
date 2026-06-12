# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/map-csm-dep.c

## Purpose
This GCC testsuite file is a compile-time OpenMP diagnostic regression for `target teams map` handling. It feeds carefully chosen directive forms into the front end and anchors expected parser or semantic failures with inline diagnostics so later OpenMP changes cannot silently relax or misplace them.

## Important APIs/Data Structures
- Testsuite contract: `dg-error` appears 5 time(s): dg-error "'close' undeclared" "" { target *-*-*; dg-error "expected '\\)' before 'always'" "" { target *-*-*; dg-error "expected expression before ',' token"; plus 2 more. `dg-warning` appears 1 time(s): dg-warning "'map' clause modifiers without comma separation is deprecated since OpenMP 5.2 \\\[-Wdeprecated-openmp\\\]".
- OpenMP or transform trigger syntax: `#pragma omp target teams map(to: B[0:8], C[0:8])`; `#pragma omp target teams map(close always present to: B[0:8], C[0:8]) // { dg-warning "'map' clause modifiers without comma separation is deprecated since OpenMP 5.2 \\\[-Wdeprecated-openmp\\\]" }`; `#pragma omp target teams map(close, always, present, to: B[0:8], C[0:8])`; `#pragma omp target teams map(close always,, present, to: B[0:8], C[0:8])`; plus 2 more pragma sites.
- Defined functions: `main`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.

## Control Flow
1. `main` is a carrier for no explicit loop. The body carries `#pragma omp target teams map(to: B[0:8], C[0:8])`; `#pragma omp target teams map(close always present to: B[0:8], C[0:8]) // { dg-warning "'map' clause modifiers without comma separation is deprecated since OpenMP 5.2 \\\[-Wdeprecated-openmp\\\]" }`; `#pragma omp target teams map(close, always, present, to: B[0:8], C[0:8])`.
2. `main` acts as the observable endpoint: it initializes data, invokes the kernel under test, and aborts when a transform changes the expected result.

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.

## Integration Points
- The source integrates with DejaGnu through inline `dg-*` annotations, so statement ordering and line placement are part of the contract.
- Inside GCC, the file primarily exercises the OpenMP parser and semantic analyzer, and some variants continue into GIMPLE lowering where `GOMP` runtime calls or dump shapes become part of the oracle.
- Target-related pragmas connect the case to offloading validation, `declare target` bookkeeping, and mapping semantics even when the source never runs on a device.

## Risks
- These tests are sensitive to diagnostic wording, source locations, and structured-block boundaries. Legitimate front-end refactors can fail them if messages move or are rephrased without coordinated updates.
- Clause legality in OpenMP often depends on exact loop-form invariants, declaration timing, and nesting rules, so seemingly harmless AST normalization changes can create false regressions or miss real ones.

## Test/Build Signals
- No explicit `dg-do` appears in the file body, so surrounding testsuite defaults determine whether the case is compile-only or executable.
- The primary pass/fail signal is diagnostic matching on annotated lines, so line numbers and statement adjacency are part of the oracle.
- Where `main` is present, a successful compile is only part of the signal; the executable must also preserve the expected value and avoid `abort()`.
