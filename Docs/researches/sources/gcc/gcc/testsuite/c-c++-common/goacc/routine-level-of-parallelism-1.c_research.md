# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/routine-level-of-parallelism-1.c

## Purpose
Test various aspects of clauses specifying incompatible levels of It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc routine. Key clauses under test include gang, routine, worker, vector, seq.

## Important APIs/Data Structures
Top-level functions: `w_1()`, `v_1()`, `g_2()`, `s_2()`, `g_3()`, `v_3()`, `v_4()`, `s_4()`, `g_5()`, `g_6()`. Directive/API surface: `#pragma acc routine`. Important clause/data-shape coverage: `gang`, `routine`, `worker`, `vector`, `seq`.

## Control Flow
The file is organized as 12 helper/test functions (`w_1`, `v_1`, `g_2`, `s_2`, `g_3`, `v_3`...), usually one per variant or regression scenario. Routine annotations are paired with later calls or redeclarations so the front end can compare call-site parallelism, repeated annotations, and declaration/definition ordering.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Routine-marked declarations are integration points with later call sites, redeclarations, and sometimes sibling files such as `*-extern.c` variants that exercise the same rule with external linkage.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Directive expectation mix: `dg-error` x258. Representative signals: `#pragma acc routine (g_1) gang gang /* { dg-error "too many 'gang' clauses" }` | `#pragma acc routine worker worker /* { dg-error "too many 'worker' clauses" }` | `#pragma acc routine vector vector /* { dg-error "too many 'vector' clauses" }` | `#pragma acc routine seq seq /* { dg-error "too many 'seq' clauses" }`.
