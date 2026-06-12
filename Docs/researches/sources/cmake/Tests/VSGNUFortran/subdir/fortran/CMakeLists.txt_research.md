# Research: sources/cmake/Tests/VSGNUFortran/subdir/fortran/CMakeLists.txt

## Purpose
This file is the local CMake entry point for Visual Studio GNU Fortran integration coverage. It declares the targets, tests, policies, or generator-specific settings that make the directory executable under CMake/CTest.

## Important APIs/Data Structures
- Core CMake commands: `cmake_minimum_required`, `project`, `function`, `set`, `file`, `add_library`, `target_link_libraries`, `message`, `try_compile`, `if`.
- Key variables/properties: `TEST_DIR`, `${result}`, `_LFORTRAN_SC_FLAG`, `VERSION`, `CMAKE_BINARY_DIR`, `CMAKE_FILES_DIRECTORY`, `WRITE`, `PROGRAM`.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `cmake_minimum_required()`, then `project()`, then continues through `function()`, `set()`, `file()`, `file()`. The main branching points are 6 `if()` blocks, 1 `function()` block.

## Dependencies
- Included CMake modules/fragments: `FortranCInterface`.
- Local file dependencies visible from the same subset: the script mostly depends on built-in CMake behavior.

## Integration Points
- CMake treats this file as the entry point when the directory is configured directly or through a parent test harness.
- At the suite level, it contributes to Visual Studio GNU Fortran integration coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The file directly drives configure/build probes, so success is visible through result variables and golden stderr/stdout/config fixtures.
- Generation/build success is a key signal because the file declares concrete targets and target properties.
