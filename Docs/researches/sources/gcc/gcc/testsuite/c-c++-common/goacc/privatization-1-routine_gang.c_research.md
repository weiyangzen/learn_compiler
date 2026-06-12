# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/privatization-1-routine_gang.c

## Purpose
OpenACC privatization: 'routine' The source mostly exercises acceptance of valid directive combinations. The main directive surface is acc declare, acc routine, acc atomic. Key clauses under test include declare, gang, routine, atomic.

## Important APIs/Data Structures
Top-level functions: `f()`. Notable globals/macros: `extern int e;`, `static int s;`, `int g;`. Data structures under test: `struct s_ss`, `struct struct`. Directive/API surface: `#pragma acc declare`, `#pragma acc routine`, `#pragma acc atomic`. Important clause/data-shape coverage: `declare`, `gang`, `routine`, `atomic`.

## Control Flow
Work is concentrated in `f()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior. Routine annotations are paired with later calls or redeclarations so the front end can compare call-site parallelism, repeated annotations, and declaration/definition ordering.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering. Cross-file references noted in comments: '../../gfortran.dg/goacc/privatization-1-routine_gang.f90'..

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Routine-marked declarations are integration points with later call sites, redeclarations, and sometimes sibling files such as `*-extern.c` variants that exercise the same rule with external linkage. Data clauses in these tests connect clause parsing to map-kind selection, struct-component bookkeeping, or device-resident symbol handling in later lowering passes.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. The file contains `TODO`/`xfail` expectations, which means some behavior is known to be unstable or intentionally not enforced on all targets/languages yet. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-fopt-info-omp-note" }; { dg-additional-options "--param=openacc-privatization=noisy" } for. Directive expectation mix: `dg-message` x1, `dg-note` x30. Representative signals: `{ dg-additional-options "-fopt-info-omp-note" }` | `{ dg-additional-options "--param=openacc-privatization=noisy" } for` | `{ dg-line l_dummy[variable c_routine 0] }` | `{ dg-message "dummy" "" { target iN-VAl-Id } l_dummy } to avoid`.
