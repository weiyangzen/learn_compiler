# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-13.c

## Purpose
PR middle-end/84725 - enable attribute nonstring for all narrow character types Verify that using attribute nonstring with all three narrow character types is accepted and using arrays and pointers to characters of all three types (including their qualified forms) declared with the attributes doesn't trigger -Wstringop-truncation warnings. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- Functions under test: `test_arrays`, `test_pointers`, `test_const_arrays`, `test_const_pointers`, `test_volatile_arrays`, `test_volatile_pointers`, `test_const_volatile_arrays`, `test_const_volatile_pointers`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `struct Arrays`, `struct Pointers`, `struct ConstArrays`, `struct ConstPointers`, `struct VolatileArrays`, `struct VolatilePointers`, `struct ConstVolatileArrays`, `struct ConstVolatilePointers`.
- File-scope state worth noticing: `};`.

## Control Flow
`main` sets up heap buffers and drives `strncpy` past the destination boundary. The interesting control path is the interceptor and ASan write diagnostic rather than any user-defined branching.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `{ dg-options "-O -Wall -Wstringop-truncation" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-13.c`, so exact source spelling and line placement are part of the contract.

## Risks
- The main risk is semantic drift between the test's narrow expectation and later compiler changes that preserve user-visible behavior but alter internal form.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `{ dg-options "-O -Wall -Wstringop-truncation" } */`.
