# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/nesting-1.c

## Purpose
OpenACC testsuite file covering acc parallel, acc loop, acc kernels, acc serial. The source mostly exercises acceptance of valid directive combinations. The main directive surface is acc parallel, acc loop, acc kernels, acc serial. Key clauses under test include loop, update, copy, copyin, enter, exit.

## Important APIs/Data Structures
Top-level functions: `f_acc_parallel()`, `f_acc_kernels()`, `f_acc_serial()`, `f_acc_data()`. Notable globals/macros: `extern int i;`. Directive/API surface: `#pragma acc parallel`, `#pragma acc loop`, `#pragma acc kernels`, `#pragma acc serial`, `#pragma acc data`. Important clause/data-shape coverage: `loop`, `update`, `copy`, `copyin`, `enter`, `exit`.

## Control Flow
The file is organized as 4 helper/test functions (`f_acc_parallel`, `f_acc_kernels`, `f_acc_serial`, `f_acc_data`), usually one per variant or regression scenario. Syntactic flow markers in the source include 9 `for` loop(s). The flow is mostly a sequence of `update`/data directives; ordering matters because the test differentiates valid clause placements from invalid ones and, in dump-based cases, inspects the lowered map kind.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Data clauses in these tests connect clause parsing to map-kind selection, struct-component bookkeeping, or device-resident symbol handling in later lowering passes.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "--param=openacc-kernels=decompose" }; { dg-additional-options "-fopt-info-all-omp" }; { dg-additional-options "--param=openacc-privatization=noisy" }. Directive expectation mix: `dg-message` x1, `dg-note` x32, `dg-optimized` x9. Representative signals: `{ dg-additional-options "--param=openacc-kernels=decompose" }` | `{ dg-additional-options "-fopt-info-all-omp" }` | `{ dg-additional-options "--param=openacc-privatization=noisy" }` | `{ dg-line l_dummy[variable c_compute 0 c_loop_i 0] }`.
