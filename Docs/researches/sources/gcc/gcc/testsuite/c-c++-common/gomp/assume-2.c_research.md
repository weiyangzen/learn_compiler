# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/assume-2.c

## Purpose
This file tests function- or statement-local openmp assume handling and the way assumptions affect diagnostics or optimization. The main constructs visible in the source are `assume no_openmp no_openmp /* { dg-error "too many 'no_openmp' clauses" } */`, `assume no_openmp_routines no_openmp_routines /* { dg-error "too many 'no_openmp_routines' clauses" } */`, `assume no_parallelism no_parallelism /* { dg-error "too many 'no_parallelism' clauses" } */`, `assume`. Representative harness expectations include `error: too many 'no_openmp' clauses`; `error: too many 'no_openmp_routines' clauses`. The file is mostly declarative; success is defined by acceptance or rejection of assumption clauses rather than runtime results.

## Important APIs/Data Structures
- OpenMP constructs under test: `assume no_openmp no_openmp /* { dg-error "too many 'no_openmp' clauses" } */`, `assume no_openmp_routines no_openmp_routines /* { dg-error "too many 'no_openmp_routines' clauses" } */`, `assume no_parallelism no_parallelism /* { dg-error "too many 'no_parallelism' clauses" } */`, `assume`, `assume foobar /* { dg-error "expected assumption clause" } */`, `assume ext_GCC_foobarbaz ext_GCC_baz 1 12 1 < 17 no_parallelism /* { dg-warning "unknown assumption clause 'ext_GCC_foobarbaz'" } */`, `assume /* { dg-error "expected`.
- Most routines are harness scaffolding; behavior is driven by whether the compiler accepts, lowers, or rejects the annotated statements.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- There is little runtime structure; the important path is the compiler pipeline from parsing to semantic validation and, for dump-based tests, tree generation.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.

## Integration Points
- The key integration point is front-end bookkeeping: scope tracking, directive context, and the rule tables for valid nesting or valid clause placement.

## Risks
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `too many 'no_openmp' clauses`, `too many 'no_openmp_routines' clauses`, `too many 'no_parallelism' clauses`.
- Assumption handling can regress either by losing scope information or by applying assumptions too aggressively in later optimization.

## Test/Build Signals
- Harness mode: implicit compile-only test unless the surrounding driver overrides it.
- Harness expectations counted in-source: `21` error markers, `2` warning markers, `0` notes, `0` messages, `0` bogus checks, `0` final dump checks.
