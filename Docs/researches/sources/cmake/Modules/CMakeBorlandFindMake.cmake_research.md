# Research: sources/cmake/Modules/CMakeBorlandFindMake.cmake

## Purpose
This module provides a Borland-specific default for the program used to drive generated makefiles. It exists to seed `CMAKE_MAKE_PROGRAM` with a conventional `make` executable name.

## Important APIs/Data Structures
- Sets `CMAKE_MAKE_PROGRAM` in the cache.
- Marks the cache entry advanced.

## Control Flow
- No branching; a single cache initialization step.

## Dependencies
- No explicit includes.
- Implicitly depends on generators or platform files choosing to include it for Borland environments.

## Integration Points
- Feeds the build-tool variable used by generators and by `CMakeCommonLanguageInclude.cmake` through the backward-compatible alias `CMAKE_BUILD_TOOL`.

## Risks
- Very small module, but it assumes the executable is discoverable as plain `make`.
- On misconfigured Borland environments the cache seed may not reflect the actual build tool location.

## Test/Build Signals
- No self-tests.
- The practical signal is whether generated make-based builds can invoke the configured make program successfully.
