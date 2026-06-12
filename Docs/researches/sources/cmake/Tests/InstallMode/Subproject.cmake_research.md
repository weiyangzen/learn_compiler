# Research: sources/cmake/Tests/InstallMode/Subproject.cmake

File profile: CMake helper script; 73 lines / 2372 characters.
Suite context: `InstallMode`. Install-mode propagation and symlink/copy semantics coverage.

## Purpose
It is a helper CMake script, using commands including `include, function, cmake_parse_arguments, if, message, endif`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `include, function, cmake_parse_arguments, if, message, endif, set, string` Referenced includes/sub-build inputs: `ExternalProject`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `function, if`.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `ExternalProject`.

## Integration Points
`sources/cmake/Tests/InstallMode/Subproject.cmake` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Symlink-versus-copy assertions are platform- and filesystem-sensitive, especially on Windows and restricted CI runners.

## Test/Build Signals
The file's main signal is successful CMake configure/generate behavior under the intended generator and policy settings.
