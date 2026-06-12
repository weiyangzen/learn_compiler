# Research: sources/cmake/Tests/CPackComponentsDEB/CMakeLists.txt

## Purpose
This top-level CMake test manifest configures the scenario under test and binds it into CMake's test or packaging harness. In this file, the focus is packaging/install behavior rather than product code, so the file's purpose is to define targets, installation layout, and assertions that other runner scripts validate.

## Important APIs/Data Structures
Build graph nodes introduced here: `mylib`, `mylibapp`, `mylibapp2`, `mylibapp3`, `mylibapp4`. Primary CMake commands exercised: `cmake_minimum_required`, `if`, `cmake_policy`, `endif`, `project`, `include`, `add_library`, `add_executable`, `target_link_libraries`, `add_subdirectory`. Important variables/data holders include `CPACK_PACKAGE_NAME`, `CPACK_PACKAGE_CONTACT`, `CPACK_PACKAGE_VENDOR`, `CPACK_PACKAGE_DESCRIPTION_SUMMARY`, `CPACK_PACKAGE_INSTALL_DIRECTORY`, `CPACK_RESOURCE_FILE_LICENSE`, `CPACK_COMPONENTS_ALL`, `CPACK_COMPONENT_APPLICATIONS_DISPLAY_NAME`.

## Control Flow
The script is driven by if=8, execute_process=5. The file alternates between local variable setup and subprocess execution, then validates the returned status/output before continuing.

## Dependencies
Direct dependencies include `GNUInstallDirs`, `CPack`, `shlibdeps-with-private-lib`, `subdir`, `CHMOD_PROG`, `system packaging tools and CPack generator support`, `the current CMake executable and its script/configure modes`.

## Integration Points
It integrates with the build graph through lightweight fixture targets whose names become link, install, or packaging inputs elsewhere. `configure_file()` is used as an integration seam to generate per-test scripts or project-specific CPack configuration from templates. The install rules are the contract consumed by CPack verification scripts.

## Risks
The file encodes pass/fail behavior through explicit `message(FATAL_ERROR|SEND_ERROR)` checks, so even small wording or control-flow changes can flip the test outcome. It depends on subprocess behavior, which makes it sensitive to host tools, environment variables, and platform-specific command output.

## Test/Build Signals
Pass/fail is communicated through explicit CMake diagnostics. Subprocess return codes and captured stdout/stderr are part of the observable test signal. Produced install trees or generated packages are the downstream build artifacts being validated.
