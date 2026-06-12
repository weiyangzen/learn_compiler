# Research: sources/cmake/Tests/CustomTransitiveProperties/object1.c

## Purpose
Implements helper symbols such as `object1` for the `CustomTransitiveProperties` test scenario.

## Important APIs/Data Structures
- function `object1()`
- string literal `CUSTOM_A_IFACE1 incorrectly not defined`
- string literal `CUSTOM_A_IFACE2 incorrectly not defined`
- string literal `CUSTOM_A_OBJECT1 incorrectly not defined`

## Control Flow
the file contributes callable helpers `object1()`.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Lives in a directory-scoped test fixture alongside `static1.c`, `static10.c`, `static11.c`, `static20.c`

## Risks
- Most runtime logic is minimal; the main risk is that the file encodes a very specific link/compile assumption for the surrounding CMake regression test.

## Test/Build Signals
- Provides symbols that other test targets must resolve at link time.
