# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/nesting-fail-1.c

## Purpose
The OpenACC specification allows nested compute constructs, but we don't It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc parallel, acc kernels, acc serial, acc data. Key clauses under test include update, copy, copyin, enter, exit, loop, routine, reduction.

## Important APIs/Data Structures
Top-level functions: `f_acc_parallel()`, `f_acc_kernels()`, `f_acc_serial()`, `f_acc_data()`, `f_acc_routine()`, `f()`. Notable globals/macros: `extern int i;`. Directive/API surface: `#pragma acc parallel`, `#pragma acc kernels`, `#pragma acc serial`, `#pragma acc data`, `#pragma acc update`, `#pragma acc enter`, `#pragma acc exit`. Important clause/data-shape coverage: `update`, `copy`, `copyin`, `enter`, `exit`, `loop`, `routine`, `reduction`, `gang`.

## Control Flow
The file is organized as 6 helper/test functions (`f_acc_parallel`, `f_acc_kernels`, `f_acc_serial`, `f_acc_data`, `f_acc_routine`, `f`), usually one per variant or regression scenario. Syntactic flow markers in the source include 3 `for` loop(s). Several loop nests are intentionally layered so the compiler must propagate or reject reduction state across nested `loop` constructs and combined constructs. Routine annotations are paired with later calls or redeclarations so the front end can compare call-site parallelism, repeated annotations, and declaration/definition ordering. The flow is mostly a sequence of `update`/data directives; ordering matters because the test differentiates valid clause placements from invalid ones and, in dump-based cases, inspects the lowered map kind.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Routine-marked declarations are integration points with later call sites, redeclarations, and sometimes sibling files such as `*-extern.c` variants that exercise the same rule with external linkage. Data clauses in these tests connect clause parsing to map-kind selection, struct-component bookkeeping, or device-resident symbol handling in later lowering passes.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. The file contains `TODO`/`xfail` expectations, which means some behavior is known to be unstable or intentionally not enforced on all targets/languages yet.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Directive expectation mix: `dg-error` x16, `dg-bogus` x9. Representative signals: `#pragma acc parallel /* { dg-bogus ".parallel. construct inside of .parallel. region" "not implemented" { xfail *-*-* } }` | `#pragma acc kernels /* { dg-bogus ".kernels. construct inside of .parallel. region" "not implemented" { xfail *-*-* } }` | `#pragma acc serial /* { dg-bogus ".serial. construct inside of .parallel. region" "not implemented" { xfail *-*-* } }` | `#pragma acc data /* { dg-error ".data. construct inside of .parallel. region" }`.
