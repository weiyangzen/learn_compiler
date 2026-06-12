# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/attrs-metadirective-3.c

## Purpose
This file tests c23/c++11 openmp attribute spelling for metadirective constructs and their lowering/selection behavior. The main constructs visible in the source are `metadirective" "gimple" } } */`. Representative harness expectations include `bogus: 'target' construct with nested 'teams' construct contains directives outside of the 'teams' construct`. It also checks GIMPLE-form rewriting instead of only parser diagnostics. The attribute spelling is the feature under test, so the file doubles as a parser-compatibility check for the C/C++ front end.

## Important APIs/Data Structures
- OpenMP constructs under test: `metadirective" "gimple" } } */`.
- Most routines are harness scaffolding; behavior is driven by whether the compiler accepts, lowers, or rejects the annotated statements.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- The source contains 1 explicit `for` loop(s); those loops are usually the carrier for clause validation, attribute rewriting, or canonical-loop checks.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.
- Required dump passes: `gimple`.

## Integration Points
- The file sits at the boundary between the C/C++ attribute parser and the OpenMP directive builder, so both subsystems must agree on syntax and payload.

## Risks
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `'target' construct with nested 'teams' construct contains directives outside of the 'teams' construct`.
- Attribute-based directives are prone to parser drift because they rely on a newer spelling path than classic pragmas.

## Test/Build Signals
- Harness mode: `/* { dg-do compile { target { c || c++11 } } } */`.
- Build/options: `/* { dg-options "-fopenmp -std=c23" { target { c } } } */` | `/* { dg-additional-options "-fdump-tree-gimple" } */` | `// { dg-additional-options "-Wno-deprecated-openmp" }`.
- Harness expectations counted in-source: `0` error markers, `0` warning markers, `0` notes, `0` messages, `1` bogus checks, `3` final dump checks.
- Representative final checks: `/* { dg-final { scan-tree-dump-not "#pragma omp metadirective" "gimple" } } */`; `/* { dg-final { scan-tree-dump-not " teams" "gimple" { target { ! offload_nvptx } } } } */`; `/* { dg-final { scan-tree-dump "variant.\[0-9\]+ = \\\[omp_next_variant\\\] OMP_NEXT_VARIANT <0,\[\r\n \]+construct context = 14\[\r\n \]+1: device = \\{arch \\(.nvptx.\\)\\}\[\r\n \]+2: >;" "gimple" { target { offload_nvptx } } } } */`.
