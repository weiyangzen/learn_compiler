# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/atomic-30.c

## Purpose
This file tests openmp atomic syntax, semantic validation, and expansion/lowering behavior. The main constructs visible in the source are `atomic capture compare`, `atomic compare`, `atomic capture compare /* { dg-error "invalid form of '#pragma omp atomic' before 'd'" "" { target c++ } .-1 } */`, `atomic compare' before '\{' token" } */`. Representative harness expectations include `error: expected expression`; `error: expected '\\\(' before ';' token`. Several checks target `atomic compare` forms, which are easy to regress in the parser or expander.

## Important APIs/Data Structures
- OpenMP constructs under test: `atomic capture compare`, `atomic compare`, `atomic capture compare /* { dg-error "invalid form of '#pragma omp atomic' before 'd'" "" { target c++ } .-1 } */`, `atomic compare' before '\{' token" } */`, `atomic compare' before ';' token" } */`, `atomic compare capture`, `atomic' before ';' token" "" { target c } } */`, `atomic compare /* { dg-error "invalid form of '#pragma omp atomic compare' before '\\\+' token" "" { target c++ } .-1 } */`.
- Most routines are harness scaffolding; behavior is driven by whether the compiler accepts, lowers, or rejects the annotated statements.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- There is little runtime structure; the important path is the compiler pipeline from parsing to semantic validation and, for dump-based tests, tree generation.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.
- Atomic cases rely on front-end canonicalization and, for dump tests, OpenMP expansion to the relevant internal builtins or lowered tree forms.

## Integration Points
- The source integrates directly with OpenMP parsing and semantic analysis, then often with GIMPLE/original/optimized dump generation.
- Target-related clauses also touch mapping and device-context validation even when the file never runs on an offload device.

## Risks
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `expected expression`, `expected '\\\(' before ';' token`, `expected '==', '<' or '>' comparison in 'if' condition`.
- Atomic tests are sensitive to operand canonicalization and clause compatibility rules; parser fixes in one form can accidentally over-accept another.

## Test/Build Signals
- Harness mode: `/* { dg-do compile } */`.
- Harness expectations counted in-source: `88` error markers, `0` warning markers, `0` notes, `0` messages, `0` bogus checks, `0` final dump checks.
