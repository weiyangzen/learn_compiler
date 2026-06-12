# Research: sources/cmake/Tests/RunCMake/InstallSbom/ReferencesNonExportedTarget-install-check.cmake

## Purpose
This post-run verification script validates the `ReferencesNonExportedTarget-install` scenario by inspecting generated files, install output, or cached state after the main CMake step has completed.

## Important APIs/Data Structures
Primary CMake commands: `file, include`. Key variables referenced: `RunCMake_TEST_INSTALL_DIR, CMAKE_CURRENT_LIST_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `file` and continues through `include` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/../Sbom/ReferencesNonExportedTarget-install-check.cmake`. Referenced companion files: `/dog.spdx.json, /../Sbom/ReferencesNonExportedTarget-install-check.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates after the main `InstallSbom` scenario runs, usually via `RunCMakeTest.cmake`, and turns generated artifacts into pass/fail assertions for `ReferencesNonExportedTarget-install-check.cmake`.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `file, include`. Companion artifacts mentioned in-file: `/dog.spdx.json, /../Sbom/ReferencesNonExportedTarget-install-check.cmake`. File snapshot: file(READ "${RunCMake_TEST_INSTALL_DIR}/dog.spdx.json" content) include(${CMAKE_CURRENT_LIST_DIR}/../Sbom/ReferencesNonExportedTarget-install-check.cmake)
