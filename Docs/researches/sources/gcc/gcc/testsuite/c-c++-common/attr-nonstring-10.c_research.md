# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-10.c

## Purpose
Test to exercise attribute "nonstring". The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is driven through builtins such as `__builtin_strncpy`.

## Important APIs and Data Structures
- Functions under test: `test_array`, `test_pointer`, `test_member_array`.
- Builtin entry points: `__builtin_strncpy`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `struct MemArrays`.
- File-scope state worth noticing: `};`.

## Control Flow
`main` sets up heap buffers and drives `strncpy` past the destination boundary. The interesting control path is the interceptor and ASan write diagnostic rather than any user-defined branching.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `{ dg-options "-O2 -Wattributes -Wstringop-truncation -ftrack-macro-expansion=0" }  */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-10.c`, so exact source spelling and line placement are part of the contract.

## Risks
- The main risk is semantic drift between the test's narrow expectation and later compiler changes that preserve user-visible behavior but alter internal form.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `{ dg-options "-O2 -Wattributes -Wstringop-truncation -ftrack-macro-expansion=0" }  */`.
