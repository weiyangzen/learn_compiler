# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-14.c

## Purpose
PR 85623 - strncmp() warns about attribute 'nonstring' incorrectly in -Wstringop-overflow. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- Functions under test: `test_strcmp_cst`, `test_strcmp_range`, `test_strncmp_cst`, `test_strncmp_range`, `test_strncasecmp`, `test_strspn`, `test_strcspn`.
- Attribute-related surface: `__attribute__`.
- Headers pulled in by the test: `../gcc.dg/range.h`.

## Control Flow
The file has only lightweight executable structure. Compilation itself is the assertion, so the control-flow shape mainly exists to anchor warnings, errors, or optimizer dumps on stable source lines.

## Dependencies
- Direct source dependencies: `../gcc.dg/range.h`.
- Compiler-mode dependencies come from DejaGnu options such as `{ dg-options "-O2 -Wstringop-overread -ftrack-macro-expansion=0" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-14.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `T (strcmp (S (3), a3[2]));   /* { dg-warning "\\\[-Wstringop-overread" } */`; `T (strcmp (S (9), a3[2]));   /* { dg-warning "\\\[-Wstringop-overread" } */`; `T (strcmp (a3[2], S (3)));   /* { dg-warning "\\\[-Wstringop-overread" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `{ dg-options "-O2 -Wstringop-overread -ftrack-macro-expansion=0" } */`.
- Diagnostic expectations: `T (strcmp (S (3), a3[2]));   /* { dg-warning "\\\[-Wstringop-overread" } */`; `T (strcmp (S (9), a3[2]));   /* { dg-warning "\\\[-Wstringop-overread" } */`; `T (strcmp (a3[2], S (3)));   /* { dg-warning "\\\[-Wstringop-overread" } */`; `T (strcmp (a3[2], S (9)));   /* { dg-warning "\\\[-Wstringop-overread" } */`.
