# Research: sources/cmake/Utilities/KWIML/CMakeLists.txt

## Purpose
- This CMake entrypoint defines the local build/test scenario for `sources/cmake/Utilities/KWIML/CMakeLists.txt` and declares how the listed sibling sources are compiled, packaged, or verified.

## Important APIs/Data Structures
- Key CMake commands used here include: `if()`, `cmake_minimum_required()`, `set()`, `project()`, `include()`, `mark_as_advanced()`, `endif()`, `else()`, `message()`, `get_property()`.
- Important variables referenced in the script include: `CMAKE_SOURCE_DIR`, `CMAKE_CURRENT_SOURCE_DIR`, `KWIML_LANGUAGES`, `lang`, `KWIML_INSTALL_INCLUDE_DIR`, `KWIML_INCLUDE_PREFIX`, `KWIML_INSTALL_INCLUDE_OPTIONS`, `CMAKE_MATCH_1`, `CMAKE_MATCH_2`, `CMAKE_MATCH_3`.

## Control Flow
- Configuration starts by declaring targets and their source lists, then attaches Visual Studio, WinRT, CLR, visibility, wrapping, or platform-specific properties based on the scenario.
- The script reads or inspects generated artifacts, derives intermediate lists, and fails fast with `message(FATAL_ERROR ...)` when expectations are not met.
- Branching is data-driven through CMake conditionals and list iteration rather than runtime code paths.

## Dependencies
- Sibling inputs in the same directory indicate its local build context: `Copyright.txt`.
- The file directly references other listed paths or filenames such as `Copyright.txt`, `abi.h`, `int.h`, `version.h`.

## Integration Points
- The script integrates into the test harness by turning missing files, property mismatches, or package-content regressions into configure/test failures.
- Included CMake modules extend the local scenario with detection helpers or shared test support.

## Risks
- Generator-specific properties and string-matched expectations can become brittle when upstream project file formats or toolchain defaults change.
- Artifact discovery through globbing can produce false positives or ambiguous matches if multiple outputs are left in the package directory.

## Test/Build Signals
- Configure and generate success are baseline signals, followed by target compilation or packaging for the declared platform.
- Negative test signaling is explicit: expectation failures terminate CMake with `FATAL_ERROR`.
