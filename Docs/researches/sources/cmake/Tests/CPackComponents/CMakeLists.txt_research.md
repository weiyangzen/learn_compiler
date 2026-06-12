# Research: sources/cmake/Tests/CPackComponents/CMakeLists.txt

## Purpose
This top-level CMake test manifest configures the scenario under test and binds it into CMake's test or packaging harness. In this file, the focus is packaging/install behavior rather than product code, so the file's purpose is to define targets, installation layout, and assertions that other runner scripts validate.

## Important APIs/Data Structures
Build graph nodes introduced here: `mylib`, `mylibapp`. Primary CMake commands exercised: `cmake_minimum_required`, `project`, `add_library`, `add_executable`, `target_link_libraries`, `if`, `set`, `endif`, `install`, `include`. Important variables/data holders include `mylib_install_to_absolute_path`, `CMAKE_INSTALL_PREFIX`, `CPACK_SET_DESTDIR`, `CPACK_PACKAGE_NAME`, `CPACK_PACKAGE_VENDOR`, `CPACK_PACKAGE_CONTACT`, `CPACK_PACKAGE_DESCRIPTION_SUMMARY`, `CPACK_PACKAGE_VERSION`.

## Control Flow
The script is driven by if=5. The flow is configure-time only: set state, optionally branch on platform or configuration variables, and emit an error when expectations are violated.

## Dependencies
Direct dependencies include `CPack`, `system packaging tools and CPack generator support`.

## Integration Points
It integrates with the build graph through lightweight fixture targets whose names become link, install, or packaging inputs elsewhere. The install rules are the contract consumed by CPack verification scripts.

## Risks
The file is part of a regression-oriented test area, so its main risk is unintended semantic drift relative to the harness that consumes it.

## Test/Build Signals
Produced install trees or generated packages are the downstream build artifacts being validated.
