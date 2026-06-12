# Research: sources/gcc/gcc/testsuite/c-c++-common/attributes-2.c

## Purpose
Checks shared attribute behavior in the C/C++ common testsuite entry `attributes-2.c`. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- There is no substantial runtime API surface; the file mostly uses declarations or expressions to trigger compiler behavior.
- Attribute-related surface: `__attribute__`.

## Control Flow
No meaningful runtime control flow is required. The declarations at file scope are enough to drive parsing and semantic checks.

## Dependencies
- The file has minimal explicit dependencies beyond the default GCC testsuite harness.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attributes-2.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `void g() __attribute__((aligned(bar))); /* { dg-error "undeclared here|not declared" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode: `compile`.
- Diagnostic expectations: `void g() __attribute__((aligned(bar))); /* { dg-error "undeclared here|not declared" } */`.
