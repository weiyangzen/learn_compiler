# Research: sources/cmake/Tests/RunCMake/InstallSbom/Requirements-install-check.cmake

## Purpose
This post-run verification script validates the `Requirements-install` scenario by inspecting generated files, install output, or cached state after the main CMake step has completed.

## Important APIs/Data Structures
Primary CMake commands: `file, include`. Key variables referenced: `RunCMake_TEST_INSTALL_DIR, CMAKE_CURRENT_LIST_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `file` and continues through `include` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/../Sbom/Requirements-install-check.cmake`. Referenced companion files: `/bar.spdx.json, /foo.spdx.json, /../Sbom/Requirements-install-check.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates after the main `InstallSbom` scenario runs, usually via `RunCMakeTest.cmake`, and turns generated artifacts into pass/fail assertions for `Requirements-install-check.cmake`.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `file, include`. Companion artifacts mentioned in-file: `/bar.spdx.json, /foo.spdx.json, /../Sbom/Requirements-install-check.cmake`. File snapshot: file(READ "${RunCMake_TEST_INSTALL_DIR}/bar.spdx.json" BAR_CONTENT) file(READ "${RunCMake_TEST_INSTALL_DIR}/foo.spdx.json" FOO_CONTENT) include(${CMAKE_CURRENT_LIST_DIR}/../Sbom/Requirements-install-check.cmake)
