# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-15.c

## Purpose
PR 85643 - attribute nonstring fails to squash -Wstringop-truncation warning. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is driven through builtins such as `__builtin_strncpy`.

## Important APIs and Data Structures
- Functions under test: `test_memarray`, `test_array`, `test_array_idx`, `test_array_off`, `test_memarray_cstidx_idx`, `test_memarray_cstidx_off`, `test_memarray_varidx_idx`, `test_memarray_varidx_off`.
- Builtin entry points: `__builtin_strncpy`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `struct A`, `struct B`.
- File-scope state worth noticing: `};`.

## Control Flow
`main` sets up heap buffers and drives `strncpy` past the destination boundary. The interesting control path is the interceptor and ASan write diagnostic rather than any user-defined branching.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `{ dg-options "-O2 -Wall -ftrack-macro-expansion=0" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-15.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `strncpy (p, s, 60);   /* { dg-bogus "-Wstringop-truncation" } */`; `strncpy (p, s, 60);   /* { dg-bogus "-Wstringop-truncation" } */`; `strncpy (p, s, sizeof b[1].a[1] - 4);   /* { dg-bogus "-Wstringop-truncation" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `{ dg-options "-O2 -Wall -ftrack-macro-expansion=0" } */`.
- Diagnostic expectations: `strncpy (p, s, 60);   /* { dg-bogus "-Wstringop-truncation" } */`; `strncpy (p, s, 60);   /* { dg-bogus "-Wstringop-truncation" } */`; `strncpy (p, s, sizeof b[1].a[1] - 4);   /* { dg-bogus "-Wstringop-truncation" } */`; `strncpy (p, s, sizeof b[1].a[1] - 4);   /* { dg-bogus "-Wstringop-truncation" "" { xfail *-*-*} } */`.
