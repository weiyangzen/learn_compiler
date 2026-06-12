# Research: sources/cmake/Tests/RunCMake/FileAPI/codemodel-v2.cmake

## Purpose
Implements a focused CMake fixture or assertion script for the `FileAPI` tests.

## Important APIs/Data Structures
Key CMake entry points include `set()`, `enable_language()`, `cmake_policy()`, `include()`, `add_library()`, `add_executable()`, `target_link_libraries()`, `set_property()`, `add_subdirectory()`, `check_ipo_supported()`.

## Control Flow
The script configures targets/properties or runs assertions in a mostly linear sequence with occasional platform or policy branches.

## Dependencies
Dependencies are `include("${CMAKE_CURRENT_LIST_DIR}/include_test.cmake")`, `include(CheckIPOSupported)`, language enablement `C`.

## Integration Points
## Integration points
included or executed as a named case within the subtree test harness.

## Risks
Primary risks are tests depend on exact failure timing and message text, so innocuous command changes can flip expectations.

## Test/Build Signals
## Test/build signals
exercises commands `add_library()`, `add_executable()`.
