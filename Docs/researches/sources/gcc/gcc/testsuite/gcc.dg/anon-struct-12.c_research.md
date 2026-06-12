# Research: sources/gcc/gcc/testsuite/gcc.dg/anon-struct-12.c

## Purpose
When using -fplan9-extensions, we support automatic conversion of pointer types, and we support referring to a typedef name directly. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is decomposed across 7 helper/test functions.

## Important APIs/Data Structures
Functions under test: void f1(struct A *p); void test1(void); void f2(struct F *p); void f3(D *p); void f4(D d); void test2(void); .... Named structs/unions/enums referenced: struct A, struct B, struct E, struct F. External interfaces referenced: extern void exit (int); extern void abort (void).

## Control Flow
Defines 7 function(s): f1, test1, f2, f3, f4, test2, main. Observable branching/iteration constructs: if x8. Notable operations in the exercised path: abort.

## Dependencies
Some behavior is delegated to external declarations supplied by libc, auxiliary test objects, or target runtime hooks.

## Integration Points
Harness mode: run. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
The main risk is silent drift between the language rule under test and the encoded harness expectation.

## Test/Build Signals
Relevant directives/comments: /* { dg-do run } */ | /* { dg-options "-fplan9-extensions" } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0. Runtime mismatches are converted into hard failures via `abort()`.
