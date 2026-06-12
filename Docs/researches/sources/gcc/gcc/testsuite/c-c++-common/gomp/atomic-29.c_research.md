# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/atomic-29.c

## Purpose
This file tests openmp atomic syntax, semantic validation, and expansion/lowering behavior. The main constructs visible in the source are `atomic compare seq_cst`, `atomic compare capture acq_rel fail acquire`, `atomic compare capture seq_cst fail relaxed weak`, `atomic compare capture`. Several checks target `atomic compare` forms, which are easy to regress in the parser or expander.

## Important APIs/Data Structures
- OpenMP constructs under test: `atomic compare seq_cst`, `atomic compare capture acq_rel fail acquire`, `atomic compare capture seq_cst fail relaxed weak`, `atomic compare capture`.
- Most routines are harness scaffolding; behavior is driven by whether the compiler accepts, lowers, or rejects the annotated statements.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- There is little runtime structure; the important path is the compiler pipeline from parsing to semantic validation and, for dump-based tests, tree generation.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.
- Required dump passes: `ompexp`.
- Atomic cases rely on front-end canonicalization and, for dump tests, OpenMP expansion to the relevant internal builtins or lowered tree forms.

## Integration Points
- The source integrates directly with OpenMP parsing and semantic analysis, then often with GIMPLE/original/optimized dump generation.

## Risks
- The main risk is silent lowering drift: the file may still compile while producing a different tree form than the test expects.
- Atomic tests are sensitive to operand canonicalization and clause compatibility rules; parser fixes in one form can accidentally over-accept another.

## Test/Build Signals
- Harness mode: `/* { dg-do compile } */`.
- Build/options: `/* { dg-additional-options "-O2 -fdump-tree-ompexp" } */` | `/* { dg-additional-options "-march=pentium" { target ia32 } } */`.
- Harness expectations counted in-source: `0` error markers, `0` warning markers, `0` notes, `0` messages, `0` bogus checks, `5` final dump checks.
- Representative final checks: `/* { dg-final { scan-tree-dump-times "\.ATOMIC_COMPARE_EXCHANGE \\\(\[^\n\r]*, 8, 5, 5\\\);" 1 "ompexp" { target sync_long_long } } } */`; `/* { dg-final { scan-tree-dump-times "\.ATOMIC_COMPARE_EXCHANGE \\\(\[^\n\r]*, 8, 4, 2\\\);" 1 "ompexp" { target sync_long_long } } } */`; `/* { dg-final { scan-tree-dump-times "\.ATOMIC_COMPARE_EXCHANGE \\\(\[^\n\r]*, 264, 5, 0\\\);" 1 "ompexp" { target sync_long_long } } } */`.
