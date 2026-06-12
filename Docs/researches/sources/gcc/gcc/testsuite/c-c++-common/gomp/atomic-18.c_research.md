# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/atomic-18.c

## Purpose
This file tests openmp atomic syntax, semantic validation, and expansion/lowering behavior. The main constructs visible in the source are `atomic update update /* { dg-error "too many atomic clauses" } */`, `atomic seq_cst release /* { dg-error "too many memory`, `atomic read release /* { dg-error "incompatible with 'release' clause" } */`, `atomic acquire write /* { dg-error "incompatible with 'acquire' clause" } */`. Representative harness expectations include `error: too many atomic clauses`; `error: too many memory order clauses`. Several checks target `atomic compare` forms, which are easy to regress in the parser or expander.

## Important APIs/Data Structures
- OpenMP constructs under test: `atomic update update /* { dg-error "too many atomic clauses" } */`, `atomic seq_cst release /* { dg-error "too many memory`, `atomic read release /* { dg-error "incompatible with 'release' clause" } */`, `atomic acquire write /* { dg-error "incompatible with 'acquire' clause" } */`, `atomic capture`, `atomic`, `atomic foobar /* { dg-error "expected 'read' 'write' 'update' 'capture' 'compare' 'weak' 'fail' 'seq_cst' 'acq_rel' 'release' 'relaxed' or 'hint' clause" } */`.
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
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `too many atomic clauses`, `too many memory order clauses`, `incompatible with 'release' clause`.
- Atomic tests are sensitive to operand canonicalization and clause compatibility rules; parser fixes in one form can accidentally over-accept another.

## Test/Build Signals
- Harness mode: implicit compile-only test unless the surrounding driver overrides it.
- Harness expectations counted in-source: `9` error markers, `0` warning markers, `0` notes, `0` messages, `0` bogus checks, `0` final dump checks.
