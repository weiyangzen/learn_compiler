# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/allocate-2.c

## Purpose
This file tests openmp allocation directives/clauses, allocator selection rules, target-region constraints, and related lowering or diagnostics. The main constructs visible in the source are `task`, `taskwait`, `parallel`, `parallel for simd`. Representative harness expectations include `error: 'x' specified in 'allocate' clause but not in an explicit privatization clause`; `error: '\[^\n\r]*foo\[^\n\r]*' is not a variable in 'allocate' clause`.

## Important APIs/Data Structures
- OpenMP constructs under test: `task`, `taskwait`, `parallel`, `parallel for simd`, `target`.
- Declared types/data carriers: `typedef enum omp_allocator_handle_t`.
- Most routines are harness scaffolding; behavior is driven by whether the compiler accepts, lowers, or rejects the annotated statements.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- The source contains 1 explicit `for` loop(s); those loops are usually the carrier for clause validation, attribute rewriting, or canonical-loop checks.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.

## Integration Points
- The source integrates directly with OpenMP parsing and semantic analysis, then often with GIMPLE/original/optimized dump generation.
- Target-related clauses also touch mapping and device-context validation even when the file never runs on an offload device.

## Risks
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `'x' specified in 'allocate' clause but not in an explicit privatization clause`, `'\[^\n\r]*foo\[^\n\r]*' is not a variable in 'allocate' clause`, `'x' appears more than once in 'allocate' clauses`.
- Scope and nesting diagnostics are a secondary risk area because these tests intentionally place directives near validity boundaries.

## Test/Build Signals
- Harness mode: implicit compile-only test unless the surrounding driver overrides it.
- Harness expectations counted in-source: `9` error markers, `2` warning markers, `0` notes, `0` messages, `0` bogus checks, `0` final dump checks.
