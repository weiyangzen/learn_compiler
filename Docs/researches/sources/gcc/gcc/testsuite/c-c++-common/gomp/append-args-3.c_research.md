# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/append-args-3.c

## Purpose
This file tests openmp declare-variant dispatch rewriting with append_args, interop objects, and optional adjust_args/device mapping. The main constructs visible in the source are `declare variant g`, `declare variant g1`, `declare variant g2`, `dispatch`. Representative harness expectations include `note: 'obj1' was declared here`; `warning: 'obj1' is used uninitialized \\\[-Wuninitialized\\\]`. It also checks GIMPLE-form rewriting instead of only parser diagnostics. The source focuses on how `dispatch` selects or rewrites calls to variant entry points.

## Important APIs/Data Structures
- OpenMP constructs under test: `declare variant g`, `declare variant g1`, `declare variant g2`, `dispatch`, `declare variant varvar`, `declare variant varvar1`, `declare variant varvar2`.
- Declared types/data carriers: `typedef enum omp_interop_t __GOMP_UINTPTR_T_ENUM`.
- Local helper entry points or test kernels: `foo`, `bar`.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- The top-level test entry points are `foo`, `bar`; each typically hosts one directive family or one diagnostic scenario.
- There are 8 `dispatch` site(s), so call rewriting and variant selection are part of the effective control flow.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.
- Required dump passes: `gimple`.
- Variant-dispatch cases additionally depend on the declare-variant matcher, interop handling, and argument-rewriting hooks.

## Integration Points
- The source integrates directly with OpenMP parsing and semantic analysis, then often with GIMPLE/original/optimized dump generation.
- `dispatch` coverage ties front-end resolution to variant metadata and interop object construction/destruction rules.

## Risks
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `'obj1' was declared here`, `'obj1' is used uninitialized \\\[-Wuninitialized\\\]`, `'obj4' was declared here`.
- Dispatch/variant tests are sensitive to argument ordering, implicit interop object synthesis, and device-pointer adjustment, so small front-end changes can miswire calls without obvious parser errors.

## Test/Build Signals
- Harness mode: implicit compile-only test unless the surrounding driver overrides it.
- Build/options: `/* { dg-additional-options "-fdump-tree-gimple -Wall" }  */`.
- Harness expectations counted in-source: `0` error markers, `2` warning markers, `2` notes, `0` messages, `0` bogus checks, `20` final dump checks.
- Representative final checks: `/* { dg-final { scan-tree-dump-times "D\.\[0-9\]+ = __builtin_omp_get_default_device \\(\\);" 8 "gimple" } }  */`; `/* { dg-final { scan-tree-dump-times "__builtin_omp_set_default_device \\(9\\);" 1 "gimple" } }  */`; `/* { dg-final { scan-tree-dump-times "__builtin_omp_set_default_device \\(5\\);" 1 "gimple" } }  */`.
