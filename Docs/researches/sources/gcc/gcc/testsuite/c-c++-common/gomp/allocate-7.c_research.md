# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/allocate-7.c

## Purpose
This file tests openmp allocation directives/clauses, allocator selection rules, target-region constraints, and related lowering or diagnostics. The main constructs visible in the source are `parallel`. Representative harness expectations include `error: 'allocate' clause allocator expression has type 'double' rather than 'omp_allocator_handle_t'`; `error: 'allocate' clause allocator expression has type 'int' rather than 'omp_allocator_handle_t'`.

## Important APIs/Data Structures
- OpenMP constructs under test: `parallel`.
- Declared types/data carriers: `typedef enum omp_allocator_handle_t`.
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
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `'allocate' clause allocator expression has type 'double' rather than 'omp_allocator_handle_t'`, `'allocate' clause allocator expression has type 'int' rather than 'omp_allocator_handle_t'`, `'allocate' clause 'align' modifier argument needs to be positive constant power of two integer expression`.
- Scope and nesting diagnostics are a secondary risk area because these tests intentionally place directives near validity boundaries.

## Test/Build Signals
- Harness mode: implicit compile-only test unless the surrounding driver overrides it.
- Harness expectations counted in-source: `8` error markers, `2` warning markers, `0` notes, `0` messages, `0` bogus checks, `0` final dump checks.
