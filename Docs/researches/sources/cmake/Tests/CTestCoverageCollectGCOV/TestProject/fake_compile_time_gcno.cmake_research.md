# Research: sources/cmake/Tests/CTestCoverageCollectGCOV/TestProject/fake_compile_time_gcno.cmake

## Purpose
simulates compiler-emitted `.gcno` coverage artifacts after the build step so the GCOV collection test can run without a real compiler pipeline.

## Important APIs/Data Structures
- `include()` is used directly in this file and drives the fixture behavior.
- `foreach()` is used directly in this file and drives the fixture behavior.
- `file()` is used directly in this file and drives the fixture behavior.
- `endforeach()` is used directly in this file and drives the fixture behavior.
- `${INFO_FILE}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${SOURCES}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${TARGET}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${source}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${SOURCE_DIR}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- Iteration is used to apply the same check pattern across multiple inputs or generated outputs.

## Dependencies
- Includes `"${INFO_FILE}"` from CMake’s module path or the local fixture tree.
- References sibling or external path `CMakeFiles/${TARGET}.dir/${source}.gcno` as an input artifact.
- References sibling or external path `${SOURCE_DIR}/${source}` as an input artifact.
- The file sits beside related fixture inputs such as `CMakeLists.txt`, `fake_run_time_gcda.cmake`, `main.cpp`, `uncovered2.cpp`.

## Integration Points
- This file feeds CTest behavior directly, either as configured test content or as a helper script used during dashboard-style execution.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.

## Test/Build Signals
- Pass/fail is encoded through explicit `message(FATAL_ERROR ...)` assertions or nonzero external command results.

