# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/attrs-tile-6.c

## Purpose
This file tests c23/c++11 openmp attribute spelling for tile and the validation of generated loop structure. The main constructs visible in the source are `attribute for`. Representative harness expectations include `error: non-rectangular 'tile'`; `error: 'tile' construct generates 1 loops with canonical form but 2 loops are needed`. The attribute spelling is the feature under test, so the file doubles as a parser-compatibility check for the C/C++ front end.

## Important APIs/Data Structures
- OpenMP constructs under test: `attribute for`.
- Most routines are harness scaffolding; behavior is driven by whether the compiler accepts, lowers, or rejects the annotated statements.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- The source contains 18 explicit `for` loop(s); those loops are usually the carrier for clause validation, attribute rewriting, or canonical-loop checks.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.

## Integration Points
- The file sits at the boundary between the C/C++ attribute parser and the OpenMP directive builder, so both subsystems must agree on syntax and payload.

## Risks
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `non-rectangular 'tile'`, `'tile' construct generates 1 loops with canonical form but 2 loops are needed`, `'tile' construct generates 2 loops with canonical form but 3 loops are needed`.
- Attribute-based directives are prone to parser drift because they rely on a newer spelling path than classic pragmas.

## Test/Build Signals
- Harness mode: `/* { dg-do compile { target { c || c++11 } } } */`.
- Build/options: `/* { dg-additional-options "-std=c23" { target c } } */`.
- Harness expectations counted in-source: `12` error markers, `0` warning markers, `0` notes, `0` messages, `0` bogus checks, `0` final dump checks.
