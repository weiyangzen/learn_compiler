# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/atomic-26.c

## Purpose
This file tests openmp atomic syntax, semantic validation, and expansion/lowering behavior. The main constructs visible in the source are `atomic compare compare /* { dg-error "too many 'compare' clauses" } */`, `atomic compare fail seq_cst fail seq_cst /* { dg-error "too many 'fail' clauses" } */`, `atomic compare fail seq_cst fail relaxed /* { dg-error "too many 'fail' clauses" } */`, `atomic compare weak weak /* { dg-error "too many 'weak' clauses" } */`. Representative harness expectations include `error: too many 'compare' clauses`; `error: too many 'fail' clauses`. Several checks target `atomic compare` forms, which are easy to regress in the parser or expander.

## Important APIs/Data Structures
- OpenMP constructs under test: `atomic compare compare /* { dg-error "too many 'compare' clauses" } */`, `atomic compare fail seq_cst fail seq_cst /* { dg-error "too many 'fail' clauses" } */`, `atomic compare fail seq_cst fail relaxed /* { dg-error "too many 'fail' clauses" } */`, `atomic compare weak weak /* { dg-error "too many 'weak' clauses" } */`, `atomic read capture /* { dg-error "'capture' clause is incompatible with 'read' or 'write' clauses" } */`, `atomic capture write /* { dg-error "'capture' clause is incompatible with 'read' or 'write' clauses" } */`, `atomic read compare /* { dg-error "'compare' clause is incompatible with 'read' or 'write' clauses" } */`, `atomic compare write /* { dg-error "'compare' clause is incompatible with 'read' or 'write' clauses" } */`.
- Most routines are harness scaffolding; behavior is driven by whether the compiler accepts, lowers, or rejects the annotated statements.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- There is little runtime structure; the important path is the compiler pipeline from parsing to semantic validation and, for dump-based tests, tree generation.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.
- Atomic cases rely on front-end canonicalization and, for dump tests, OpenMP expansion to the relevant internal builtins or lowered tree forms.

## Integration Points
- The source integrates directly with OpenMP parsing and semantic analysis, then often with GIMPLE/original/optimized dump generation.

## Risks
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `too many 'compare' clauses`, `too many 'fail' clauses`, `too many 'weak' clauses`.
- Atomic tests are sensitive to operand canonicalization and clause compatibility rules; parser fixes in one form can accidentally over-accept another.

## Test/Build Signals
- Harness mode: `/* { dg-do compile } */`.
- Harness expectations counted in-source: `26` error markers, `0` warning markers, `0` notes, `0` messages, `0` bogus checks, `0` final dump checks.
