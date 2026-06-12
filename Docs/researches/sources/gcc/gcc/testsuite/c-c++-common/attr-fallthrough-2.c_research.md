# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-fallthrough-2.c

## Purpose
PR c/7652. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- Functions under test: `fn`.
- Attribute-related surface: `__attribute__`.

## Control Flow
The main semantic structure is a `switch` statement whose cases are chosen to trigger warnings or suppressions around enumerators, fallthrough markers, or flag-style combinations.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "-Wall -Wextra -Wno-unused -Wno-implicit-fallthrough" } */`.
- Target gating matters: `/* { dg-warning "empty declaration" "" { target c } .-1 } */`; `/* { dg-warning "ignored" "" { target c++ } .-2 } */`; `/* { dg-warning "empty declaration" "" { target c } .-1 } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-fallthrough-2.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `/* { dg-warning "empty declaration" "" { target c } .-1 } */`; `/* { dg-warning "ignored" "" { target c++ } .-2 } */`; `/* { dg-warning "empty declaration" "" { target c } .-1 } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `/* { dg-options "-Wall -Wextra -Wno-unused -Wno-implicit-fallthrough" } */`.
- Diagnostic expectations: `/* { dg-warning "empty declaration" "" { target c } .-1 } */`; `/* { dg-warning "ignored" "" { target c++ } .-2 } */`; `/* { dg-warning "empty declaration" "" { target c } .-1 } */`; `/* { dg-warning "ignored" "" { target c++ } .-2 } */`.
- Target gating: `/* { dg-warning "empty declaration" "" { target c } .-1 } */`; `/* { dg-warning "ignored" "" { target c++ } .-2 } */`; `/* { dg-warning "empty declaration" "" { target c } .-1 } */`; `/* { dg-warning "ignored" "" { target c++ } .-2 } */`.
