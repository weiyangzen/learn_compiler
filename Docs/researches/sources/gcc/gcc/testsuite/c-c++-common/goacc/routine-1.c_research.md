# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/routine-1.c

## Purpose
Ensure that routines with a certain level of parallelism can be called. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc routine, acc kernels, acc parallel, acc serial. Key clauses under test include gang, routine, worker, vector, seq, num_gangs, num_workers, vector_length.

## Important APIs/Data Structures
Top-level functions: `gang()`, `worker()`, `vector()`, `seq()`, `main()`. Directive/API surface: `#pragma acc routine`, `#pragma acc kernels`, `#pragma acc parallel`, `#pragma acc serial`. Important clause/data-shape coverage: `gang`, `routine`, `worker`, `vector`, `seq`, `num_gangs`, `num_workers`, `vector_length`.

## Control Flow
The file is organized as 5 helper/test functions (`gang`, `worker`, `vector`, `seq`, `main`), usually one per variant or regression scenario. Routine annotations are paired with later calls or redeclarations so the front end can compare call-site parallelism, repeated annotations, and declaration/definition ordering.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Routine-marked declarations are integration points with later call sites, redeclarations, and sometimes sibling files such as `*-extern.c` variants that exercise the same rule with external linkage.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-Wopenacc-parallelism" } for testing/documenting. Directive expectation mix: `dg-warning` x9. Representative signals: `{ dg-additional-options "-Wopenacc-parallelism" } for testing/documenting` | `{ dg-warning "region is gang partitioned but does not contain gang partitioned code" "" { target *-*-* } .+3 }` | `{ dg-warning "region is worker partitioned but does not contain worker partitioned code" "" { target *-*-* } .+2 }` | `{ dg-warning "region is vector partitioned but does not contain vector partitioned code" "" { target *-*-* } .+1 }`.
