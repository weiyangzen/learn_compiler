# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/routine-5.c

## Purpose
Miscellaneous OpenACC routine front end checking. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc routine. Key clauses under test include routine, worker, target, vector, declare, gang.

## Important APIs/Data Structures
Top-level functions: `PC2()`, `PC3()`, `ex2()`, `Foo()`, `func1()`, `func2()`, `func3()`, `func4()`, `func5()`, `func6()`. Notable globals/macros: `int a;`, `typedef struct c c;`, `struct d {} d;`, `typedef struct c_2 c_2;`, `struct d_2 {} d_2;`, `using namespace g;`. Data structures under test: `struct PC`, `struct c`, `struct d`, `struct c_2`. Directive/API surface: `#pragma acc routine`. Important clause/data-shape coverage: `routine`, `worker`, `target`, `vector`, `declare`, `gang`.

## Control Flow
The file is organized as 10 helper/test functions (`PC2`, `PC3`, `ex2`, `Foo`, `func1`, `func2`...), usually one per variant or regression scenario. Syntactic flow markers in the source include 1 conditional site(s). Routine annotations are paired with later calls or redeclarations so the front end can compare call-site parallelism, repeated annotations, and declaration/definition ordering.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Routine-marked declarations are integration points with later call sites, redeclarations, and sometimes sibling files such as `*-extern.c` variants that exercise the same rule with external linkage. Data clauses in these tests connect clause parsing to map-kind selection, struct-component bookkeeping, or device-resident symbol handling in later lowering passes.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. The file contains `TODO`/`xfail` expectations, which means some behavior is known to be unstable or intentionally not enforced on all targets/languages yet. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Directive expectation mix: `dg-error` x63, `dg-bogus` x3. Representative signals: `#pragma acc routine /* { dg-error ".#pragma acc routine. must be at file scope" }` | `void PC1( /* { dg-bogus "variable or field .PC1. declared void" "TODO" { xfail c++ } }` | `{ dg-error ".#pragma acc routine. must be at file scope" "" { target c } .-1 }` | `{ dg-error ".#pragma. is not allowed here" "" { target c++ } .-2 }`.
