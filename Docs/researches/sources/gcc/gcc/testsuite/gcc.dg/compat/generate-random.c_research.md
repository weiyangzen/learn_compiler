# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/generate-random.c

## Purpose
Implements the non-reentrant wrapper layer around the compatibility random generator so tests can use libc-like `random` entry points backed by the local state machine.

## Important APIs/Data Structures
Key macros include `TYPE_0`, `BREAK_0`, `DEG_0`, `SEP_0`, `TYPE_1`, `BREAK_1`, `DEG_1`, `SEP_1`, `TYPE_2`, `BREAK_2`. Direct function bodies in this file include `generate_srandom`, `generate_initstate`, `generate_setstate`, `generate_random`.

## Control Flow
The non-reentrant wrappers keep one process-global state block and forward operations to the reentrant helpers. Calls to initialize or switch state update that global cursor, and `generate_random` returns the next value from the active state.

## Dependencies
Direct includes: `limits.h`, `stdlib.h`, `generate-random.h`. The implementation depends only on standard headers plus the sibling compatibility header; it intentionally avoids libc `random` symbols by providing its own prefixed entry points.

## Integration Points
It is a shared helper consumed by sibling files in the `generate-random` test family, not a standalone executable test. The three files together form a small library inside the testsuite; other compatibility tests can include the header and link against these prefixed symbols without colliding with system libc.

## Risks
The generator logic manipulates raw state pointers and encoded state metadata, so off-by-one or invalid-size bugs would silently desynchronize the stream across tests.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
