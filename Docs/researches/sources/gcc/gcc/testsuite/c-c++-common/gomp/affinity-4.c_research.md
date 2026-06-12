# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/affinity-4.c

## Purpose
This file tests openmp task affinity parsing, semantic checks, and lowering behavior. The main constructs visible in the source are `task affinity iterator  a`, `task affinity iterator for = 0  2  a /* { dg-error "expected" } */`, `task affinity iterator 5 = 0  2  a /* { dg-error "expected" } */`, `task affinity iterator i  0  2  a /* { dg-error "expected '='|name a type|expected" } */`. Representative harness expectations include `error: 'iterator' undeclared `; `error: found ':' in nested-name-specifier, expected '::'`.

## Important APIs/Data Structures
- OpenMP constructs under test: `task affinity iterator  a`, `task affinity iterator for = 0  2  a /* { dg-error "expected" } */`, `task affinity iterator 5 = 0  2  a /* { dg-error "expected" } */`, `task affinity iterator i  0  2  a /* { dg-error "expected '='|name a type|expected" } */`, `task affinity iterator i = 0 1  2  a /* { dg-error "expected" } */`, `task affinity iterator i = 0 1  2  a`, `task affinity iterator i = 0  1  2  3  a /* { dg-error "expected '.'" } */`, `task affinity iterator i = 0  2 3  a /* { dg-error "expected" } */`.
- Declared types/data carriers: `struct S`, `struct U`.
- Most routines are harness scaffolding; behavior is driven by whether the compiler accepts, lowers, or rejects the annotated statements.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- There is little runtime structure; the important path is the compiler pipeline from parsing to semantic validation and, for dump-based tests, tree generation.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.

## Integration Points
- The source integrates directly with OpenMP parsing and semantic analysis, then often with GIMPLE/original/optimized dump generation.

## Risks
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `'iterator' undeclared `, `found ':' in nested-name-specifier, expected '::'`, `'iterator' has not been declared`.

## Test/Build Signals
- Harness mode: implicit compile-only test unless the surrounding driver overrides it.
- Harness expectations counted in-source: `38` error markers, `0` warning markers, `0` notes, `0` messages, `0` bogus checks, `0` final dump checks.
