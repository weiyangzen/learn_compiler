# Research: sources/cmake/Source/cmDependsJava.h

## Purpose
Declares the Java dependency scanner type used by Makefile generators.

## Important APIs/Data Structures
- `cmDependsJava` derives from `cmDepends`.
- Overrides `WriteDependencies` and `CheckDependencies`.
- Exposes only a default constructor/destructor and deletes copy operations.

## Control Flow
The class fits the same scanner lifecycle as other `cmDepends` subclasses: write dependency information during generation and validate cached information later.

## Dependencies
Depends on `cmDepends.h` and basic string/stream headers.

## Integration Points
This declaration lets Java targets participate in the generic dependency-scanner infrastructure even though the implementation is minimal.

## Risks
The interface suggests fuller behavior than the current `.cxx` provides, so maintainers need to know that Java dependency handling is intentionally lightweight here.

## Test/Build Signals
Build coverage ensures the class remains compatible with the base scanner API. Runtime confidence must come from Java generator integration tests.
