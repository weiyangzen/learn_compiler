# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/clause-dups-1.c

## Purpose
This file tests duplicate-clause diagnostics across many openmp constructs. The main constructs visible in the source are `parallel`, `for`, `simd`, `teams`. Representative harness expectations include `error: too many 'proc_bind' clauses`; `error: too many 'schedule' clauses`. This is effectively a clause-combination catalog used to keep validation rules stable across many directive families.

## Important APIs/Data Structures
- OpenMP constructs under test: `parallel`, `for`, `simd`, `teams`, `distribute`, `single`, `loop bind thread`, `task`.
- Most routines are harness scaffolding; behavior is driven by whether the compiler accepts, lowers, or rejects the annotated statements.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- The source contains 36 explicit `for` loop(s); those loops are usually the carrier for clause validation, attribute rewriting, or canonical-loop checks.
- The apparent branching density is mostly synthetic: it enumerates combinations of directives/clauses rather than implementing an application algorithm.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.

## Integration Points
- The source integrates directly with OpenMP parsing and semantic analysis, then often with GIMPLE/original/optimized dump generation.

## Risks
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `too many 'proc_bind' clauses`, `too many 'schedule' clauses`, `too many 'collapse' clauses`.
- Scope and nesting diagnostics are a secondary risk area because these tests intentionally place directives near validity boundaries.

## Test/Build Signals
- Harness mode: implicit compile-only test unless the surrounding driver overrides it.
- Build/options: `// { dg-additional-options "-Wno-deprecated-openmp" }`.
- Harness expectations counted in-source: `104` error markers, `0` warning markers, `0` notes, `0` messages, `0` bogus checks, `0` final dump checks.
