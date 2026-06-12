# Research: sources/cmake/Tests/WatcomRuntimeLibrary/CMakeLists.txt

## Purpose
- This CMake entrypoint defines the local build/test scenario for `sources/cmake/Tests/WatcomRuntimeLibrary/CMakeLists.txt` and declares how the listed sibling sources are compiled, packaged, or verified.

## Important APIs/Data Structures
- Key CMake commands used here include: `cmake_minimum_required()`, `cmake_policy()`, `project()`, `function()`, `set()`, `foreach()`, `try_compile()`, `if()`, `message()`, `else()`.
- Important variables referenced in the script include: `threads`, `dll`, `rtl`, `rtl`, `CMAKE_CURRENT_BINARY_DIR`, `rtl`, `CMAKE_CURRENT_SOURCE_DIR`, `src`, `verify_def_${threads`, `verify_def_${dll`.

## Control Flow
- Configuration starts by declaring targets and their source lists, then attaches Visual Studio, WinRT, CLR, visibility, wrapping, or platform-specific properties based on the scenario.
- Branching is data-driven through CMake conditionals and list iteration rather than runtime code paths.

## Dependencies
- Sibling inputs in the same directory indicate its local build context: `verify.c`, `verify.cxx`, `verify.h`.
- The file directly references other listed paths or filenames such as `verify.c`, `verify.cxx`.

## Integration Points
- No strong local signal beyond the file body itself.

## Risks
- Generator-specific properties and string-matched expectations can become brittle when upstream project file formats or toolchain defaults change.
- Direct flag rewriting is sensitive to compiler default changes and may silently miss equivalent flags in newer toolsets.

## Test/Build Signals
- Configure and generate success are baseline signals, followed by target compilation or packaging for the declared platform.
