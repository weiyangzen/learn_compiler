# Research: sources/cmake/Utilities/cm3p/Setup.Configuration.h

## Purpose
This wrapper header re-exports `cmvssetup/Setup.Configuration.h` from a stable CMake-local path. Unlike the other `cm3p` shims, it does not branch between system and vendored copies inside this file.

## Important APIs/Data Structures
- `#pragma once` is the only guard mechanism; there are no declarations of its own.

## Control Flow
- The header unconditionally re-exports the upstream include and performs no branching or additional preprocessing logic.

## Dependencies
- It also depends on the chosen header actually being available at the system or vendored path encoded in this shim.

## Integration Points
- This file is the narrow integration seam that lets the rest of the codebase include a single `cm3p/...` path regardless of how the dependency was configured.

## Risks
- The wrapper is intentionally thin, so most risk comes from configuration drift: if the macro choice and available headers disagree, the build fails at include time.

## Test/Build Signals
- The primary signal is compile-time success for translation units that include this wrapper under both bundled and system-dependency configurations.
- Because the wrapper adds no runtime logic, there are no standalone behavioral tests beyond successful preprocessing/compilation and correct link selection.
