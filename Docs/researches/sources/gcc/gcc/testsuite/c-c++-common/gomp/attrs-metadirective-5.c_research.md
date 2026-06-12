# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/attrs-metadirective-5.c

## Purpose
This file tests c23/c++11 openmp attribute spelling for metadirective constructs and their lowering/selection behavior. The main constructs visible in the source are `attribute metadirective`, `metadirective" "original" } } */`, `target" 1 "original" } } */`, `teams" 1 "original" } } */`. It inspects the original-tree dump to ensure the front end preserves the intended OpenMP form. The attribute spelling is the feature under test, so the file doubles as a parser-compatibility check for the C/C++ front end.

## Important APIs/Data Structures
- OpenMP constructs under test: `attribute metadirective`, `metadirective" "original" } } */`, `target" 1 "original" } } */`, `teams" 1 "original" } } */`, `distribute" 1 "original" } } */`, `parallel" 2 "original" } } */`, `for" 2 "original" } } */`.
- Most routines are harness scaffolding; behavior is driven by whether the compiler accepts, lowers, or rejects the annotated statements.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- The source contains 1 explicit `for` loop(s); those loops are usually the carrier for clause validation, attribute rewriting, or canonical-loop checks.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.
- Required dump passes: `original`.

## Integration Points
- The file sits at the boundary between the C/C++ attribute parser and the OpenMP directive builder, so both subsystems must agree on syntax and payload.
- Target-related clauses also touch mapping and device-context validation even when the file never runs on an offload device.

## Risks
- The main risk is silent lowering drift: the file may still compile while producing a different tree form than the test expects.
- Attribute-based directives are prone to parser drift because they rely on a newer spelling path than classic pragmas.

## Test/Build Signals
- Harness mode: `/* { dg-do compile { target { c || c++11 } } } */`.
- Build/options: `/* { dg-options "-fopenmp -std=c23" { target { c } } } */` | `/* { dg-additional-options "-fdump-tree-original" } */` | `// { dg-additional-options "-Wno-deprecated-openmp" }`.
- Harness expectations counted in-source: `0` error markers, `0` warning markers, `0` notes, `0` messages, `0` bogus checks, `6` final dump checks.
- Representative final checks: `/* { dg-final { scan-tree-dump-not "#pragma omp metadirective" "original" } } */`; `/* { dg-final { scan-tree-dump-times "#pragma omp target" 1 "original" } } */`; `/* { dg-final { scan-tree-dump-times "#pragma omp teams" 1 "original" } } */`.
