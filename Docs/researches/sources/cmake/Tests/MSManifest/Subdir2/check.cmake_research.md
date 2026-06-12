# Research: sources/cmake/Tests/MSManifest/Subdir2/check.cmake

File profile: CMake helper script; 22 lines / 939 characters.
Suite context: `MSManifest`. Windows manifest embedding and merge behavior coverage.

## Purpose
It is a helper CMake script, using commands including `file, if, message, else, endif`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `file, if, message, else, endif`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `if`.

## Dependencies
Dependencies are mostly implicit in CMake itself: built-in commands, generator properties, and whatever toolchain the test enables.

## Integration Points
`sources/cmake/Tests/MSManifest/Subdir2/check.cmake` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Manifest merge behavior is highly toolchain-specific and can be hard to diagnose from CTest failures alone.

## Test/Build Signals
The file's main signal is successful CMake configure/generate behavior under the intended generator and policy settings.
