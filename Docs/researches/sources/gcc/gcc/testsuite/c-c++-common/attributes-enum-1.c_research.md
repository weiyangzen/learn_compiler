# Research: sources/gcc/gcc/testsuite/c-c++-common/attributes-enum-1.c

## Purpose
Test enumerators with attributes. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- Functions under test: `f`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `enum E`.
- File-scope state worth noticing: `};`.

## Control Flow
The file has only lightweight executable structure. Compilation itself is the assertion, so the control-flow shape mainly exists to anchor warnings, errors, or optimizer dumps on stable source lines.

## Dependencies
- The file has minimal explicit dependencies beyond the default GCC testsuite harness.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attributes-enum-1.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `i += A; /* { dg-warning ".A. is deprecated" } */`; `i += B; /* { dg-warning ".B. is deprecated" } */`; `i += C; /* { dg-warning ".C. is deprecated" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode: `compile`.
- Diagnostic expectations: `i += A; /* { dg-warning ".A. is deprecated" } */`; `i += B; /* { dg-warning ".B. is deprecated" } */`; `i += C; /* { dg-warning ".C. is deprecated" } */`; `i += D; /* { dg-warning ".D. is deprecated" } */`.
