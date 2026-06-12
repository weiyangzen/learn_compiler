# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/all-memory-2.c

## Purpose
This file tests the special omp_all_memory locator, including where it is reserved and where it is legal in depend-style operands. The main constructs visible in the source are `task`. Representative harness expectations include `bogus: expected`; `bogus: 'omp_all_memory' may only be used in OpenMP 'depend' clause`. Because OpenMP is disabled for this test, the file mainly guards tokenization and fallback parsing behavior.

## Important APIs/Data Structures
- OpenMP constructs under test: `task`.
- Declared types/data carriers: `struct omp_all_memory`, `union omp_all_memory`, `enum omp_all_memory`, `enum E`.
- Most routines are harness scaffolding; behavior is driven by whether the compiler accepts, lowers, or rejects the annotated statements.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- There is little runtime structure; the important path is the compiler pipeline from parsing to semantic validation and, for dump-based tests, tree generation.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.

## Integration Points
- The source plugs into the standard GCC testsuite path for front-end OpenMP verification.

## Risks
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `expected`, `'omp_all_memory' may only be used in OpenMP 'depend' clause`.

## Test/Build Signals
- Harness mode: implicit compile-only test unless the surrounding driver overrides it.
- Build/options: `/* { dg-options "-fno-openmp" } */`.
- Harness expectations counted in-source: `0` error markers, `0` warning markers, `0` notes, `0` messages, `7` bogus checks, `0` final dump checks.
