# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/affinity-6.c

## Purpose
This file tests openmp task affinity parsing, semantic checks, and lowering behavior. The main constructs visible in the source are `parallel`, `task affinity d e[bar 5)] f[4:10]`, `task affinity iterator j=bar 0):bar 1):bar 2  a[bar j)]`, `task affinity iterator j=bar 0):bar 1):bar 2  a[bar j+1)] b[bar j+2)] c[bar j+3)]`. Representative harness expectations include `note: enclosing 'parallel'`; `error: 'f' not specified in enclosing 'parallel'`. It also checks GIMPLE-form rewriting instead of only parser diagnostics.

## Important APIs/Data Structures
- OpenMP constructs under test: `parallel`, `task affinity d e[bar 5)] f[4:10]`, `task affinity iterator j=bar 0):bar 1):bar 2  a[bar j)]`, `task affinity iterator j=bar 0):bar 1):bar 2  a[bar j+1)] b[bar j+2)] c[bar j+3)]`.
- Local helper entry points or test kernels: `foobar`.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- The top-level test entry points are `foobar`; each typically hosts one directive family or one diagnostic scenario.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.
- Required dump passes: `gimple`.

## Integration Points
- The source integrates directly with OpenMP parsing and semantic analysis, then often with GIMPLE/original/optimized dump generation.

## Risks
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `enclosing 'parallel'`, `'f' not specified in enclosing 'parallel'`, `'e' not specified in enclosing 'parallel'`.

## Test/Build Signals
- Harness mode: implicit compile-only test unless the surrounding driver overrides it.
- Build/options: `/* { dg-additional-options "-fdump-tree-gimple" } */`.
- Harness expectations counted in-source: `7` error markers, `0` warning markers, `3` notes, `0` messages, `0` bogus checks, `0` final dump checks.
