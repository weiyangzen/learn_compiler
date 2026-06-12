# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/affinity-7.c

## Purpose
This file tests openmp task affinity parsing, semantic checks, and lowering behavior. The main constructs visible in the source are `task affinity iterator i=4:2  iterator[i] `, `task affinity iterator`, `task affinity iterator[4:3]`, `task affinity iterator i=4:2  iterator i)[2] `. It inspects the original-tree dump to ensure the front end preserves the intended OpenMP form.

## Important APIs/Data Structures
- OpenMP constructs under test: `task affinity iterator i=4:2  iterator[i] `, `task affinity iterator`, `task affinity iterator[4:3]`, `task affinity iterator i=4:2  iterator i)[2] `, `task affinity iterator j)[4]`, `task affinity iterator int i=4:2:1\\):iterator\\\[SAVE_EXPR <i>\\\]\\)" 1 "original" } } */`, `task affinity iterator\\)" 1 "original" } } */`, `task affinity iterator\\\[4\\\]\\)" 1 "original" } } */`.
- Most routines are harness scaffolding; behavior is driven by whether the compiler accepts, lowers, or rejects the annotated statements.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- There is little runtime structure; the important path is the compiler pipeline from parsing to semantic validation and, for dump-based tests, tree generation.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.
- Required dump passes: `original`.

## Integration Points
- The source integrates directly with OpenMP parsing and semantic analysis, then often with GIMPLE/original/optimized dump generation.

## Risks
- The main risk is silent lowering drift: the file may still compile while producing a different tree form than the test expects.

## Test/Build Signals
- Harness mode: implicit compile-only test unless the surrounding driver overrides it.
- Build/options: `/* { dg-additional-options "-fdump-tree-original" }  */`.
- Harness expectations counted in-source: `0` error markers, `0` warning markers, `0` notes, `0` messages, `0` bogus checks, `5` final dump checks.
- Representative final checks: `/* { dg-final { scan-tree-dump-times "#pragma omp task affinity\\(iterator\\(int i=4:2:1\\):iterator\\\[SAVE_EXPR <i>\\\]\\)" 1 "original" } } */`; `/* { dg-final { scan-tree-dump-times "#pragma omp task affinity\\(iterator\\)" 1 "original" } } */`; `/* { dg-final { scan-tree-dump-times "#pragma omp task affinity\\(iterator\\\[4\\\]\\)" 1 "original" } } */`.
