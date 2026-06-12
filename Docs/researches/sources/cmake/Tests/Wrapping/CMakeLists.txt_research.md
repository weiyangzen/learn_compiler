# Research: sources/cmake/Tests/Wrapping/CMakeLists.txt

## Purpose
- This CMake entrypoint defines the local build/test scenario for `sources/cmake/Tests/Wrapping/CMakeLists.txt` and declares how the listed sibling sources are compiled, packaged, or verified.

## Important APIs/Data Structures
- Key CMake commands used here include: `cmake_minimum_required()`, `project()`, `set_directory_properties()`, `set()`, `if()`, `else()`, `endif()`, `add_executable()`, `include()`, `message()`.
- Important variables referenced in the script include: `Wrapping_BINARY_DIR`, `Wrapping_BINARY_DIR`, `EXECUTABLE_OUTPUT_PATH`, `EXECUTABLE_OUTPUT_PATH`, `CMAKE_CFG_INTDIR`, `EXE_EXT`, `QT_INCLUDE_DIR`, `CMAKE_CURRENT_BINARY_DIR`, `CMAKE_CURRENT_SOURCE_DIR`, `CMAKE_CURRENT_BINARY_DIR`.

## Control Flow
- Configuration starts by declaring targets and their source lists, then attaches Visual Studio, WinRT, CLR, visibility, wrapping, or platform-specific properties based on the scenario.
- The script reads or inspects generated artifacts, derives intermediate lists, and fails fast with `message(FATAL_ERROR ...)` when expectations are not met.
- Branching is data-driven through CMake conditionals and list iteration rather than runtime code paths.

## Dependencies
- Sibling inputs in the same directory indicate its local build context: `Wrap.c`, `fakefluid.cxx`, `itkWrapperConfig.cxx`, `qtnoqtmain.cxx`, `qtwrappingmain.cxx`, `vtkExcluded.cxx`, `vtkExcluded.h`, `vtkIncluded.cxx`.
- The file directly references other listed paths or filenames such as `Wrap.c`, `fakefluid.cxx`, `qtnoqtmain.cxx`, `qtwrappingmain.cxx`, `vtkTestMoc.h`, `wrapFLTK.cxx`, `wrapping.cxx`.

## Integration Points
- Included CMake modules extend the local scenario with detection helpers or shared test support.

## Risks
- Generator-specific properties and string-matched expectations can become brittle when upstream project file formats or toolchain defaults change.

## Test/Build Signals
- Configure and generate success are baseline signals, followed by target compilation or packaging for the declared platform.
