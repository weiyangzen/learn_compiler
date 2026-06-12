# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-opt-1.c

## Purpose
PR c/70255. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- Functions under test: `fn1`, `fn2`, `fn3`, `fn4`, `fn5`.
- Attribute-related surface: `__attribute__`.

## Control Flow
The file has only lightweight executable structure. Compilation itself is the assertion, so the control-flow shape mainly exists to anchor warnings, errors, or optimizer dumps on stable source lines.

## Dependencies
- The file has minimal explicit dependencies beyond the default GCC testsuite harness.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-opt-1.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `double fn1 (double, double) __attribute__ ((optimize ("no-associative-math"))); /* { dg-warning "optimization attribute" } */`; `double fn3 (double, double) __attribute__ ((optimize ("O2,no-associative-math"))); /* { dg-warning "optimization attribute" } */`; `double fn4 (double, double) __attribute__ ((optimize ("O2,no-associative-math"))); /* { dg-warning "optimization attribute" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode: `compile`.
- Diagnostic expectations: `double fn1 (double, double) __attribute__ ((optimize ("no-associative-math"))); /* { dg-warning "optimization attribute" } */`; `double fn3 (double, double) __attribute__ ((optimize ("O2,no-associative-math"))); /* { dg-warning "optimization attribute" } */`; `double fn4 (double, double) __attribute__ ((optimize ("O2,no-associative-math"))); /* { dg-warning "optimization attribute" } */`.
