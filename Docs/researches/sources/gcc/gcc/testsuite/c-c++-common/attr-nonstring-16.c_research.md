# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-16.c

## Purpose
PR middle-end/85602 - -Wsizeof-pointer-memaccess for strncat with size of source. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- Functions under test: `test_strncat_nonstring_cst`, `test_strncat_nonstring_var`, `test_strncat_string_1_1`, `test_strncat_string_1_2`, `test_strncat_string_1_3`, `test_strncat_string_2_1`, `test_strncat_string_2_2`, `test_strncat_string_2_3`.
- Attribute-related surface: `__attribute__`.
- Headers pulled in by the test: `../gcc.dg/range.h`.
- Named types or declarations that carry the scenario: `typedef size_t`.
- File-scope state worth noticing: `NONSTR char nd3[3][3];`; `NONSTR char nd4[4][4];`; `NONSTR char nd5[5][5];`; `NONSTR char ns3[3][3];`.

## Control Flow
`main` sets up heap buffers and drives `strncpy` past the destination boundary. The interesting control path is the interceptor and ASan write diagnostic rather than any user-defined branching.

## Dependencies
- Direct source dependencies: `../gcc.dg/range.h`.
- Compiler-mode dependencies come from DejaGnu options such as `{ dg-options "-O2 -Wno-array-bounds -Wsizeof-pointer-memaccess -Wstringop-truncation -ftrack-macro-expansion=0" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-16.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `T (strncat (d, ns3[1], 4));     /* { dg-warning "argument 2 declared attribute .nonstring. is smaller than the specified bound 4" } */`; `T (strncat (d, ns4[1], 5));     /* { dg-warning "argument 2 declared attribute .nonstring. is smaller than the specified bound 5" } */`; `T (strncat (nd3[1], ns3[1], 3));     /* { dg-warning "specified bound 3 equals destination size" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `{ dg-options "-O2 -Wno-array-bounds -Wsizeof-pointer-memaccess -Wstringop-truncation -ftrack-macro-expansion=0" } */`.
- Diagnostic expectations: `T (strncat (d, ns3[1], 4));     /* { dg-warning "argument 2 declared attribute .nonstring. is smaller than the specified bound 4" } */`; `T (strncat (d, ns4[1], 5));     /* { dg-warning "argument 2 declared attribute .nonstring. is smaller than the specified bound 5" } */`; `T (strncat (nd3[1], ns3[1], 3));     /* { dg-warning "specified bound 3 equals destination size" } */`; `T (strncat (nd3[1], ns3[1], 4));     /* { dg-warning "argument 2 declared attribute .nonstring. is smaller than the specified bound 4|specified bound 4 exceeds destination size 3" } */`.
