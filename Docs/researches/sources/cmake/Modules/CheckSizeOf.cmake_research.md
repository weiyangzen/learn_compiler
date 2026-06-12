# Research: sources/cmake/Modules/CheckSizeOf.cmake

## Purpose
Acts as a compatibility shim for the older `CheckSizeOf` module name rather than providing its own probe implementation.

## Important APIs/Data Structures
The file contains no public macro or function body of its own. Its operative API is the compatibility `message()` that points users to `CheckTypeSize`.

## Control Flow
Control flow is linear and trivial: the file emits a compatibility diagnostic and defers users toward the newer type-size checking module.

## Dependencies
Its only dependency is the surrounding configure environment capable of printing the compatibility message.

## Integration Points
This file exists so older projects that still include `CheckSizeOf` receive a clear migration path instead of silent breakage.

## Risks
Because it is only a shim, the main risk is user confusion if downstream scripts expect historical behavior beyond the compatibility notice.

## Test/Build Signals
The only direct signal is the emitted compatibility message during configuration.
