# Research: sources/cmake/Modules/TestForAnsiForScope.cxx

## Purpose
Probe source that distinguishes modern `for`-scope behavior from legacy behavior where the loop variable leaks outside the loop.

## Important APIs/Data Structures
- Outer `int i;`
- Inner `for (int i = 0; i < 1; ++i)`.
- `(void)i;` after the loop.

## Control Flow
- The file compiles only if the inner `int i` remains scoped to the loop and the outer `i` is still visible afterward.

## Dependencies
- Requires only a C++ compiler.

## Integration Points
- Consumed by `TestForANSIForScope.cmake` via `try_compile`.

## Risks
- It encodes one narrow scoping rule and assumes compile failure is attributable to the scoping behavior.

## Test/Build Signals
- Compile success means ANSI/standard `for` scoping support.
