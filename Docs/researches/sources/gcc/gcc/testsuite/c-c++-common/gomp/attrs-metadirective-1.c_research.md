# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/attrs-metadirective-1.c

## Purpose
This file tests c23/c++11 openmp attribute spelling for metadirective constructs and their lowering/selection behavior. The main constructs visible in the source are `attribute metadirective`. Representative harness expectations include `error: too many 'otherwise' or 'default' clauses in 'metadirective'`; `error: unknown directive name before '\\)' token`. The attribute spelling is the feature under test, so the file doubles as a parser-compatibility check for the C/C++ front end.

## Important APIs/Data Structures
- OpenMP constructs under test: `attribute metadirective`.
- Most routines are harness scaffolding; behavior is driven by whether the compiler accepts, lowers, or rejects the annotated statements.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- The source contains 7 explicit `for` loop(s); those loops are usually the carrier for clause validation, attribute rewriting, or canonical-loop checks.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.

## Integration Points
- The file sits at the boundary between the C/C++ attribute parser and the OpenMP directive builder, so both subsystems must agree on syntax and payload.

## Risks
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `too many 'otherwise' or 'default' clauses in 'metadirective'`, `unknown directive name before '\\)' token`, `'where' is not valid for 'metadirective'`.
- Attribute-based directives are prone to parser drift because they rely on a newer spelling path than classic pragmas.

## Test/Build Signals
- Harness mode: `/* { dg-do compile { target { c || c++11 } } } */`.
- Build/options: `/* { dg-options "-fopenmp -std=c23" { target { c } } } */` | `// { dg-additional-options "-Wno-deprecated-openmp" }`.
- Harness expectations counted in-source: `7` error markers, `0` warning markers, `0` notes, `0` messages, `0` bogus checks, `0` final dump checks.
