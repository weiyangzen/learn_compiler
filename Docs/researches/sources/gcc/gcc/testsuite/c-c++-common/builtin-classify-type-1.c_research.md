# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-classify-type-1.c

## Purpose
Verifies `__builtin_classify_type` classifications across language constructs. The test is expected to execute under DejaGnu rather than only compile. The interesting compiler surface is driven through builtins such as `__builtin_classify_type`.

## Important APIs and Data Structures
- Functions under test: `main`.
- Builtin entry points: `__builtin_classify_type`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `enum E`, `struct S`, `union U`, `struct T`.

## Control Flow
Execution is single-entry through `main`, with the body arranged to hit the exact builtin, library call, or undefined behavior pattern this testsuite case cares about.

## Dependencies
- Target gating matters: `/* { dg-do run { target { c || c++11 } } } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/builtin-classify-type-1.c`, so exact source spelling and line placement are part of the contract.

## Risks
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode: `run`.
- Target gating: `/* { dg-do run { target { c || c++11 } } } */`.
