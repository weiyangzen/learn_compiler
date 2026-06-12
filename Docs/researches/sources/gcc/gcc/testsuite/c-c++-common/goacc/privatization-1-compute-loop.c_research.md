# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/privatization-1-compute-loop.c

## Purpose
OpenACC privatization: 'loop' construct inside compute construct The source mostly exercises acceptance of valid directive combinations. The main directive surface is acc parallel, acc loop, acc atomic. Key clauses under test include collapse, private, loop, atomic.

## Important APIs/Data Structures
Top-level functions: `f()`. Notable globals/macros: `extern int e;`, `static int s;`, `int g;`. Data structures under test: `struct s_ss`, `struct struct`. Directive/API surface: `#pragma acc parallel`, `#pragma acc loop`, `#pragma acc atomic`. Important clause/data-shape coverage: `collapse`, `private`, `loop`, `atomic`.

## Control Flow
Work is concentrated in `f()`, which hosts the directive sequences and any loops used to trigger the expected compiler behavior. Syntactic flow markers in the source include 2 `for` loop(s).

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering. Cross-file references noted in comments: '../../gfortran.dg/goacc/privatization-1-compute-loop.f90'..

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. The file contains `TODO`/`xfail` expectations, which means some behavior is known to be unstable or intentionally not enforced on all targets/languages yet. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-fopt-info-omp-note" }; { dg-additional-options "--param=openacc-privatization=noisy" } for. Directive expectation mix: `dg-message` x1, `dg-note` x32. Representative signals: `{ dg-additional-options "-fopt-info-omp-note" }` | `{ dg-additional-options "--param=openacc-privatization=noisy" } for` | `{ dg-line l_dummy[variable c_loop 0] }` | `{ dg-message "dummy" "" { target iN-VAl-Id } l_dummy } to avoid`.
