# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/atomic-22.c

## Purpose
This file tests openmp atomic syntax, semantic validation, and expansion/lowering behavior. The main constructs visible in the source are `atomic release`, `atomic read`, `requires atomic_default_mem_order acq_rel /* { dg-error "'atomic_default_mem_order' clause used lexically after first 'atomic' construct without memory`. Representative harness expectations include `error: 'atomic_default_mem_order' clause used lexically after first 'atomic' construct without memory order clause`.

## Important APIs/Data Structures
- OpenMP constructs under test: `atomic release`, `atomic read`, `requires atomic_default_mem_order acq_rel /* { dg-error "'atomic_default_mem_order' clause used lexically after first 'atomic' construct without memory`.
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
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `'atomic_default_mem_order' clause used lexically after first 'atomic' construct without memory order clause`.
- Atomic tests are sensitive to operand canonicalization and clause compatibility rules; parser fixes in one form can accidentally over-accept another.

## Test/Build Signals
- Harness mode: implicit compile-only test unless the surrounding driver overrides it.
- Harness expectations counted in-source: `1` error markers, `0` warning markers, `0` notes, `0` messages, `0` bogus checks, `0` final dump checks.
