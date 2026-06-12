# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-12.c

## Purpose
PR middle-end/83131 - c-c++/common/attr-nonstring-3 failure for strcmp tests on PowerPC. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- Functions under test: `warn_strcmp_cst_1`, `warn_strcmp_cst_2`, `warn_strcmp_cst_3`, `warn_strcmp_cst_4`, `warn_strncmp_cst_1`, `warn_strncmp_cst_2`, `nowarn_strncmp_cst_1`, `nowarn_strncmp_cst_2`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `typedef size_t`.
- File-scope state worth noticing: `enum { N = sizeof ar5[2] };`; `enum { X = sizeof ar5[2] + 1 };`.

## Control Flow
The file has only lightweight executable structure. Compilation itself is the assertion, so the control-flow shape mainly exists to anchor warnings, errors, or optimizer dumps on stable source lines.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `{ dg-options "-O2 -Wstringop-overflow -ftrack-macro-expansion=0" }  */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-12.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `return strcmp ("barfoobazquxcorge1", arx[3]);       /* { dg-warning "argument 2 declared attribute .nonstring." } */`; `return strcmp (arx[3], "foobarbazquxcorge1");       /* { dg-warning "argument 1 declared attribute .nonstring." } */`; `return strncmp ("12345", ar5[2], X);   /* { dg-warning "argument 2 declared attribute .nonstring." } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `{ dg-options "-O2 -Wstringop-overflow -ftrack-macro-expansion=0" }  */`.
- Diagnostic expectations: `return strcmp ("barfoobazquxcorge1", arx[3]);       /* { dg-warning "argument 2 declared attribute .nonstring." } */`; `return strcmp (arx[3], "foobarbazquxcorge1");       /* { dg-warning "argument 1 declared attribute .nonstring." } */`; `return strncmp ("12345", ar5[2], X);   /* { dg-warning "argument 2 declared attribute .nonstring." } */`; `return strncmp (ar5[2], "12345", X);   /* { dg-warning "argument 1 declared attribute .nonstring." } */`.
