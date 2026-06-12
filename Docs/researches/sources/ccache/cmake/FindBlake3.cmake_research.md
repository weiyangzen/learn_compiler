# Research: sources/ccache/cmake/FindBlake3.cmake

## Purpose
This custom finder resolves the Blake3 dependency by preferring a suitable system installation and otherwise signaling that the bundled copy should be used.

## Important APIs/Data Structures
- Cache/search variables: `BLAKE3_INCLUDE_DIR`, `BLAKE3_LIBRARY`.
- Imported target: `dep_blake3` when a system library is found.
- Metadata hook: `register_dependency(Blake3, origin, version)`.

## Control Flow
The module short-circuits if already found, respects `DEP_BLAKE3=BUNDLED`, otherwise searches headers and libraries, parses `BLAKE3_VERSION_STRING` from `blake3.h`, creates an imported target if the version is sufficient, and logs a bundled fallback message if not.

## Dependencies
It depends on `Utils.cmake` for `register_dependency` and on either a system Blake3 install or a separate bundled-source path elsewhere in the project.

## Integration Points
- Activated from `Dependencies.cmake`.
- Feeds `ccache_framework` through the `dep_blake3` target referenced in `src/ccache/CMakeLists.txt`.

## Risks
The bundled fallback here only announces intent; it does not create the bundled target itself, so overall correctness relies on another layer defining `dep_blake3` when system lookup fails.

## Test/Build Signals
Configuration messages identifying `SYSTEM (...)` or bundled fallback are the main signals. Link success of targets using `dep_blake3` is the final validation.
