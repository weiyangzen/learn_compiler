# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/routine-2.c

## Purpose
Test invalid use of the OpenACC 'routine' directive. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is acc routine. Key clauses under test include gang, declare, routine, nohost.

## Important APIs/Data Structures
There are no substantive function bodies; the file is mostly top-level declarations and directives. Directive/API surface: `#pragma acc routine`. Important clause/data-shape coverage: `gang`, `declare`, `routine`, `nohost`.

## Control Flow
Control flow is mostly implicit: top-level directives are attached directly to declarations, prototypes, or empty statements to trigger parser checks. Routine annotations are paired with later calls or redeclarations so the front end can compare call-site parallelism, repeated annotations, and declaration/definition ordering.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenACC front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers. Routine-marked declarations are integration points with later call sites, redeclarations, and sometimes sibling files such as `*-extern.c` variants that exercise the same rule with external linkage.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Directive expectation mix: `dg-error` x2. Representative signals: `#pragma acc routine (nothing) gang /* { dg-error "not been declared" }` | `#pragma acc routine nohost nohost /* { dg-error "too many 'nohost' clauses" }`.
