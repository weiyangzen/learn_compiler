# Research: sources/cmake/Tests/VSGNUFortran/subdir/CMakeLists.txt

## Purpose
This file is the local CMake entry point for Visual Studio GNU Fortran integration coverage. It declares the targets, tests, policies, or generator-specific settings that make the directory executable under CMake/CTest.

## Important APIs/Data Structures
- Core CMake commands: `include`, `cmake_add_fortran_subdirectory`.
- Key variables/properties: `PROJECT`, `ARCHIVE_DIR`, `CMAKE_ARCHIVE_OUTPUT_DIRECTORY`, `RUNTIME_DIR`, `CMAKE_RUNTIME_OUTPUT_DIRECTORY`, `LIBRARIES`, `CMAKE_COMMAND_LINE`, `DCMAKE_RUNTIME_OUTPUT_DIRECTORY`.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `include()`, then `cmake_add_fortran_subdirectory()`.

## Dependencies
- Included CMake modules/fragments: `CMakeAddFortranSubdirectory`.
- Local file dependencies visible from the same subset: the script mostly depends on built-in CMake behavior.

## Integration Points
- CMake treats this file as the entry point when the directory is configured directly or through a parent test harness.
- At the suite level, it contributes to Visual Studio GNU Fortran integration coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The relevant signal is whether CMake accepts the script and whether parent harness logic observes the expected side effects.
