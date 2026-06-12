# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-object-size-common.h

## Purpose
Testsuite role: `support header`. It is the shared runtime harness for many object-size and dynamic-object-size execute tests.

## Important APIs/Data Structures
Exports `FAIL`, `EXPECT`, and `DONE` macros plus libc-style prototypes used by many object-size runtime tests. Notable data/layout artifacts: typedefs size_t; macros FAIL, DONE, EXPECT.

## Control Flow
The header contributes macro-level control flow: `FAIL` increments `nfails`, `EXPECT` compares an observed size against an expected value, and `DONE` aborts if any failure accumulated.

## Dependencies
Calls or references libc-style entry points such as alloca, calloc, exit, free, malloc, memcpy, memset, strcpy, and 2 more.

## Integration Points
This header is the shared integration layer for the object-size execute tests: source files include it to get consistent failure accounting, output formatting, and minimal libc declarations.

## Risks
Changes here can invalidate many runtime object-size tests at once because the macros are shared.

## Test/Build Signals
No standalone build signal; this header is validated indirectly by the execute tests that include it.
