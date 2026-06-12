# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-2.c

## Purpose
Test to exercise attribute "nonstring". The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is driven through builtins such as `__builtin_strncpy`.

## Important APIs and Data Structures
- Functions under test: `test_array`, `test_pointer`, `test_member_array`.
- Builtin entry points: `__builtin_strncpy`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `struct MemArrays`.
- File-scope state worth noticing: `NONSTR char gns3[3];`; `char NONSTR gns4[4];`; `char gns5[5] NONSTR;`; `};`.

## Control Flow
`main` sets up heap buffers and drives `strncpy` past the destination boundary. The interesting control path is the interceptor and ASan write diagnostic rather than any user-defined branching.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `{ dg-options "-O2 -Wattributes -Wstringop-truncation -ftrack-macro-expansion=0" }  */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-2.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `strncpy (gs3, "", 0);           /* { dg-warning "destination unchanged after copying no bytes" } */`; `strncpy (gs3, "a", 1);          /* { dg-warning "output truncated before terminating nul copying 1 byte from a string of the same length" } */`; `strncpy (gs3, "abc", 3);        /* { dg-warning "output truncated before terminating nul copying 3 bytes from a string of the same length" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `{ dg-options "-O2 -Wattributes -Wstringop-truncation -ftrack-macro-expansion=0" }  */`.
- Diagnostic expectations: `strncpy (gs3, "", 0);           /* { dg-warning "destination unchanged after copying no bytes" } */`; `strncpy (gs3, "a", 1);          /* { dg-warning "output truncated before terminating nul copying 1 byte from a string of the same length" } */`; `strncpy (gs3, "abc", 3);        /* { dg-warning "output truncated before terminating nul copying 3 bytes from a string of the same length" } */`.
