# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/append-args-interop.c

## Purpose
This file tests openmp declare-variant dispatch rewriting with append_args, interop objects, and optional adjust_args/device mapping. The main constructs visible in the source are `declare variant repl1`, `dispatch`. It also checks GIMPLE-form rewriting instead of only parser diagnostics. The source focuses on how `dispatch` selects or rewrites calls to variant entry points.

## Important APIs/Data Structures
- OpenMP constructs under test: `declare variant repl1`, `dispatch`.
- Declared types/data carriers: `typedef enum omp_interop_t __GOMP_UINTPTR_T_ENUM`.
- Most routines are harness scaffolding; behavior is driven by whether the compiler accepts, lowers, or rejects the annotated statements.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- There are 1 `dispatch` site(s), so call rewriting and variant selection are part of the effective control flow.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.
- Required dump passes: `gimple`.
- Variant-dispatch cases additionally depend on the declare-variant matcher, interop handling, and argument-rewriting hooks.

## Integration Points
- The source integrates directly with OpenMP parsing and semantic analysis, then often with GIMPLE/original/optimized dump generation.
- `dispatch` coverage ties front-end resolution to variant metadata and interop object construction/destruction rules.

## Risks
- The main risk is silent lowering drift: the file may still compile while producing a different tree form than the test expects.
- Dispatch/variant tests are sensitive to argument ordering, implicit interop object synthesis, and device-pointer adjustment, so small front-end changes can miswire calls without obvious parser errors.

## Test/Build Signals
- Harness mode: `/* { dg-do compile } */`.
- Build/options: `/* { dg-additional-options "-fdump-tree-gimple" } */`.
- Harness expectations counted in-source: `0` error markers, `0` warning markers, `0` notes, `0` messages, `0` bogus checks, `3` final dump checks.
- Representative final checks: `/* { dg-final { scan-tree-dump "__builtin_GOMP_interop \\(D\.\[0-9\]+, 2, &interopobjs\.\[0-9\]+, &tgt_tgtsync\.\[0-9\]+," "gimple" } } */`; `/* { dg-final { scan-tree-dump "__builtin_GOMP_interop \\(D\.\[0-9\]+, 0, 0B, 0B, 0B, 0, 0B, 2, &interopobjs\.\[0-9\]+," "gimple" } } */`; `/* { dg-final { scan-tree-dump "repl1 \\(obj1, interop\.\[0-9\]+, interop\.\[0-9\]+\\)" "gimple" } } */`.
