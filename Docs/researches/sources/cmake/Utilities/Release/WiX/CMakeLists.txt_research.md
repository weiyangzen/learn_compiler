# Research: sources/cmake/Utilities/Release/WiX/CMakeLists.txt

## Purpose
- This CMake entrypoint defines the local build/test scenario for `sources/cmake/Utilities/Release/WiX/CMakeLists.txt` and declares how the listed sibling sources are compiled, packaged, or verified.

## Important APIs/Data Structures
- Key CMake commands used here include: `add_subdirectory()`, `if()`, `set()`, `else()`, `endif()`, `file()`.
- Important variables referenced in the script include: `CMAKE_CURRENT_BINARY_DIR`, `CMAKE_CURRENT_BINARY_DIR`, `CUSTOM_ACTION_OUTPUT`, `CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
- The script reads or inspects generated artifacts, derives intermediate lists, and fails fast with `message(FATAL_ERROR ...)` when expectations are not met.
- Branching is data-driven through CMake conditionals and list iteration rather than runtime code paths.

## Dependencies
- Its dependencies are primarily CMake built-ins, generator-specific properties, and files enumerated in the script.

## Integration Points
- No strong local signal beyond the file body itself.

## Risks
- Generator-specific properties and string-matched expectations can become brittle when upstream project file formats or toolchain defaults change.

## Test/Build Signals
- No strong local signal beyond the file body itself.
