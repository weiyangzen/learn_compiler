# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/readonly-1.c

## Purpose
Not visible in 'original' dump; handled via 'offload_vars'. It validates lowering or tree-dump shape rather than only parse success. The main directive surface is acc declare, acc parallel, acc cache, acc kernels. Key clauses under test include copy, copyin, declare, enter.

## Important APIs/Data Structures
Top-level functions: `main()`. Notable globals/macros: `int a[32], b[32];`. Data structures under test: `struct S`. Directive/API surface: `#pragma acc declare`, `#pragma acc parallel`, `#pragma acc cache`, `#pragma acc kernels`, `#pragma acc serial`, `#pragma acc data`. Important clause/data-shape coverage: `copy`, `copyin`, `declare`, `enter`.

## Control Flow
Work is concentrated in `main()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering; OpenACC-to-OpenMP/tree-dump passes; dump passes: original.

## Integration Points
This test integrates with the DejaGnu harness through `dg-final` dump assertions, so it is coupled to GCC internal IR spelling and pass scheduling as well as front-end acceptance. Data clauses in these tests connect clause parsing to map-kind selection, struct-component bookkeeping, or device-resident symbol handling in later lowering passes.

## Risks
Dump-based assertions are sensitive to IR formatting, pass renaming, and small lowering refactors that do not change user-visible behavior. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-fdump-tree-original" }. Directive expectation mix: `dg-final` x13. Representative signals: `{ dg-additional-options "-fdump-tree-original" }` | `{ dg-final { scan-tree-dump-times "(?n)#pragma acc declare map\\(to:y\\) map\\(readonly,to:s\\) map\\(readonly,to:x\\)" 1 "original" } }` | `{ dg-final { scan-tree-dump-times "(?n)#pragma acc parallel map\\(to:y\\\[0\\\] \\\[len: \[0-9\]+\\\]\\) .+ map\\(readonly,to:\\*s.ptr \\\[len: \[0-9\]+\\\]\\) .+ map\\(readonly,to:x\\\[0\\\] \\\[len: \[0-9\]+\\\]\\)" 1 "original" { target { c } } } }` | `{ dg-final { scan-tree-dump-times "(?n)#pragma acc kernels map\\(to:y\\\[0\\\] \\\[len: \[0-9\]+\\\]\\) .+ map\\(readonly,to:\\*s.ptr \\\[len: \[0-9\]+\\\]\\) .+ map\\(readonly,to:x\\\[0\\\] \\\[len: \[0-9\]+\\\]\\)" 1 "original" { target { c } } } }`. Dump verification count: 13 `dg-final` assertion(s).
