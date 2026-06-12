# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/assumes-4.c

## Purpose
This file tests file-scope openmp assumes directives and the front-end validation of assumption clauses. The main constructs visible in the source are `assumes no_openmp /* { dg-error "'#pragma omp assumes' may only be used`, `assumes' may only be used`. Representative harness expectations include `error: '#pragma omp assumes' may only be used at file scope`; `error: '#pragma omp assumes' may only be used at file or namespace scope`. The file is mostly declarative; success is defined by acceptance or rejection of assumption clauses rather than runtime results.

## Important APIs/Data Structures
- OpenMP constructs under test: `assumes no_openmp /* { dg-error "'#pragma omp assumes' may only be used`, `assumes' may only be used`.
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
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `'#pragma omp assumes' may only be used at file scope`, `'#pragma omp assumes' may only be used at file or namespace scope`.
- Assumption handling can regress either by losing scope information or by applying assumptions too aggressively in later optimization.

## Test/Build Signals
- Harness mode: implicit compile-only test unless the surrounding driver overrides it.
- Harness expectations counted in-source: `2` error markers, `0` warning markers, `0` notes, `0` messages, `0` bogus checks, `0` final dump checks.
