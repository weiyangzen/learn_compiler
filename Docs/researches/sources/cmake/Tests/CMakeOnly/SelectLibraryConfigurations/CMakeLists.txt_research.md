# Research: sources/cmake/Tests/CMakeOnly/SelectLibraryConfigurations/CMakeLists.txt

## Purpose
This `CMakeLists.txt` acts as the control file for a focused regression scenario. It sets up variables, commands, and assertions needed for that one test surface.

## Important APIs/Data Structures
Locally defined helpers: `check_slc`. Primary CMake commands exercised: `cmake_minimum_required`, `project`, `include`, `macro`, `message`, `select_library_configurations`, `if`, `endif`, `endmacro`, `get_property`. Important variables/data holders include `NOTYPE_RELONLY_LIBRARY_RELEASE`, `NOTYPE_DBGONLY_LIBRARY_DEBUG`, `NOTYPE_RELDBG_LIBRARY_RELEASE`, `NOTYPE_RELDBG_LIBRARY_DEBUG`, `CMAKE_BUILD_TYPE`, `OPTONLY_LIBRARY_RELEASE`, `DBGONLY_LIBRARY_RELEASE`, `SAME_LIBRARY_RELEASE`.

## Control Flow
The script is driven by macro=1, if=3. The flow is configure-time only: set state, optionally branch on platform or configuration variables, and emit an error when expectations are violated.

## Dependencies
Direct dependencies include `${CMAKE_ROOT}/Modules/SelectLibraryConfigurations.cmake`.

## Integration Points
Its main integration point is the surrounding regression harness that locates this file by path and interprets its success/failure behavior.

## Risks
The file encodes pass/fail behavior through explicit `message(FATAL_ERROR|SEND_ERROR)` checks, so even small wording or control-flow changes can flip the test outcome. Pattern-based assertions can fail if error text or path normalization changes across platforms.

## Test/Build Signals
Pass/fail is communicated through explicit CMake diagnostics. Compile-probe result variables are treated as the build signal under test.
