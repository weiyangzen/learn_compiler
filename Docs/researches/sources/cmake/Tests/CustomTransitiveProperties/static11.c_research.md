# Research: sources/cmake/Tests/CustomTransitiveProperties/static11.c

## Purpose
Implements helper symbols such as `static11` for the `CustomTransitiveProperties` test scenario.

## Important APIs/Data Structures
- function `static11()`

## Control Flow
the file contributes callable helpers `static11()`.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Lives in a directory-scoped test fixture alongside `object1.c`, `static1.c`, `static10.c`, `static20.c`

## Risks
- The artifact is intentionally tiny, which is good for isolation but means failures often reflect surrounding CMake wiring rather than the file itself.

## Test/Build Signals
- Provides symbols that other test targets must resolve at link time.
