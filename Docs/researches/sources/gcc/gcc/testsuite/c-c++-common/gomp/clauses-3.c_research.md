# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/clauses-3.c

## Purpose
This file tests broad clause-combination coverage for openmp constructs, including valid mixes and targeted diagnostics. The main constructs visible in the source are `declare target`, `declare target enter baz`, `target`. This is effectively a clause-combination catalog used to keep validation rules stable across many directive families.

## Important APIs/Data Structures
- OpenMP constructs under test: `declare target`, `declare target enter baz`, `target`.
- Declared types/data carriers: `struct T`, `struct S`, `struct S s =`.
- Most routines are harness scaffolding; behavior is driven by whether the compiler accepts, lowers, or rejects the annotated statements.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- The apparent branching density is mostly synthetic: it enumerates combinations of directives/clauses rather than implementing an application algorithm.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.

## Integration Points
- The source integrates directly with OpenMP parsing and semantic analysis, then often with GIMPLE/original/optimized dump generation.
- `declare target` coverage ties the parser to target-region metadata used later by offload-related compilation stages.
- Target-related clauses also touch mapping and device-context validation even when the file never runs on an offload device.

## Risks
- The main risk is silent lowering drift: the file may still compile while producing a different tree form than the test expects.
- Scope and nesting diagnostics are a secondary risk area because these tests intentionally place directives near validity boundaries.

## Test/Build Signals
- Harness mode: implicit compile-only test unless the surrounding driver overrides it.
- Build/options: `// { dg-additional-options "-Wno-deprecated-openmp" }`.
- Harness expectations counted in-source: `0` error markers, `0` warning markers, `0` notes, `0` messages, `0` bogus checks, `0` final dump checks.
