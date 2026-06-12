# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-simd-5.c

## Purpose
Exercises GNU attribute parsing and semantics for `attr-simd-5.c`. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- Functions under test: `simd_attr`, `simd_attr2`.
- Attribute-related surface: `__attribute__`.

## Control Flow
The file has only lightweight executable structure. Compilation itself is the assertion, so the control-flow shape mainly exists to anchor warnings, errors, or optimizer dumps on stable source lines.

## Dependencies
- The file has minimal explicit dependencies beyond the default GCC testsuite harness.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-simd-5.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `int simd_attr (void) { return 0; } /* { dg-error "only 'inbranch' and 'notinbranch'" } */`; `int simd_attr2 (void) { return 0; } /* { dg-error "wrong number of arguments specified" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode: `compile`.
- Diagnostic expectations: `int simd_attr (void) { return 0; } /* { dg-error "only 'inbranch' and 'notinbranch'" } */`; `int simd_attr2 (void) { return 0; } /* { dg-error "wrong number of arguments specified" } */`.
