# Research: sources/cmake/Source/cmDependencyProvider.h

## Purpose
Declares a small value object describing a dependency provider command and the dependency-resolution methods it supports.

## Important APIs/Data Structures
- `cmDependencyProvider::Method` enumerates supported hooks: `FindPackage` and `FetchContentMakeAvailableSerial`.
- Constructor stores a command string and a vector of methods.
- Accessors: `GetCommand`, `GetMethods`, and `SupportsMethod`.

## Control Flow
The type is passive. Construction captures provider metadata, and `SupportsMethod` performs a linear search through the registered methods to answer capability checks.

## Dependencies
Uses only standard containers and algorithms plus `cmConfigure.h`.

## Integration Points
This header is intended for code that brokers external dependency resolution. The provider object can be passed around as configuration describing which CMake dependency entry points should delegate to an external command.

## Risks
Capabilities are stored as a plain vector, so duplicates are possible and lookup is linear. There is no validation of the command string or method list at construction time.

## Test/Build Signals
Build risk is low because the type is simple and header-only. Useful tests would cover method membership checks and move/copy behavior of the stored command and vector.
