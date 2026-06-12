# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/update-if_present-2.c

## Purpose
Test invalid usages of the if_present clause. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc routine, acc enter, acc exit, acc data. Key clauses under test include gang, present, if_present, routine, copy, copyin, enter, copyout.

## Important APIs/Data Structures
Top-level functions: `t1()`, `t2()`. Directive/API surface: `#pragma acc routine`, `#pragma acc enter`, `#pragma acc exit`, `#pragma acc data`, `#pragma acc declare`, `#pragma acc init`, `#pragma acc shutdown`, `#pragma acc update`. Important clause/data-shape coverage: `gang`, `present`, `if_present`, `routine`, `copy`, `copyin`, `enter`, `copyout`, `exit`, `declare`.

## Control Flow
The file is organized as 2 helper/test functions (`t1`, `t2`), usually one per variant or regression scenario. Syntactic flow markers in the source include 4 `for` loop(s). Routine annotations are paired with later calls or redeclarations so the front end can compare call-site parallelism, repeated annotations, and declaration/definition ordering. The flow is mostly a sequence of `update`/data directives; ordering matters because the test differentiates valid clause placements from invalid ones and, in dump-based cases, inspects the lowered map kind.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Routine-marked declarations are integration points with later call sites, redeclarations, and sometimes sibling files such as `*-extern.c` variants that exercise the same rule with external linkage. Data clauses in these tests connect clause parsing to map-kind selection, struct-component bookkeeping, or device-resident symbol handling in later lowering passes.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Directive expectation mix: `dg-error` x9. Representative signals: `#pragma acc routine gang if_present /* { dg-error "'if_present' is not valid" }` | `#pragma acc enter data copyin(a) if_present /* { dg-error "'if_present' is not valid" }` | `#pragma acc exit data copyout(a) if_present /* { dg-error "'if_present' is not valid" }` | `#pragma acc data copy(a) if_present /* { dg-error "'if_present' is not valid" }`.
