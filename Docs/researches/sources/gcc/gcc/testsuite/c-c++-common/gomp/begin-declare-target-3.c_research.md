# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/begin-declare-target-3.c

## Purpose
This file tests block-scoped begin/end declare target forms, nesting, and clause restrictions. The main constructs visible in the source are `begin declare target`, `end declare target`. Representative harness expectations include `error: 'b' in declare target directive does not have mappable type`; `error: 'c' in declare target directive does not have mappable type`.

## Important APIs/Data Structures
- OpenMP constructs under test: `begin declare target`, `end declare target`.
- Most routines are harness scaffolding; behavior is driven by whether the compiler accepts, lowers, or rejects the annotated statements.

## Control Flow
- Control flow is mostly compiler-facing: small functions or declarations isolate one directive form at a time so a single parse/lowering failure is easy to attribute.
- There is little runtime structure; the important path is the compiler pipeline from parsing to semantic validation and, for dump-based tests, tree generation.

## Dependencies
- The file depends on the GCC `dg` testsuite harness for expected diagnostics and, where present, dump scanning.
- It exercises the OpenMP-aware C/C++ front end and the clause/construct validators behind `#pragma omp` or `[[omp::...]]` spellings.

## Integration Points
- The key integration point is front-end bookkeeping: scope tracking, directive context, and the rule tables for valid nesting or valid clause placement.
- `declare target` coverage ties the parser to target-region metadata used later by offload-related compilation stages.
- Target-related clauses also touch mapping and device-context validation even when the file never runs on an offload device.

## Risks
- Regressions are most likely to show up as changed diagnostic text or acceptance/rejection behavior around `'b' in declare target directive does not have mappable type`, `'c' in declare target directive does not have mappable type`, `'d' in declare target directive does not have mappable type`.
- Scope and nesting diagnostics are a secondary risk area because these tests intentionally place directives near validity boundaries.

## Test/Build Signals
- Harness mode: `/* { dg-do compile } */`.
- Build/options: `/* { dg-options "-fopenmp" } */`.
- Harness expectations counted in-source: `6` error markers, `0` warning markers, `0` notes, `0` messages, `0` bogus checks, `0` final dump checks.
