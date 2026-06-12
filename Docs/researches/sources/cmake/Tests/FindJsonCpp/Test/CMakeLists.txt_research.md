# Research: sources/cmake/Tests/FindJsonCpp/Test/CMakeLists.txt

## Purpose
This file locates JsonCpp and wires the result into the test build; defines build targets such as test_jsoncpp_tgt, test_jsoncpp_var.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, set, find_package, add_executable, target_link_libraries, add_test, target_include_directories.
- Imported targets or namespaces referenced: JsonCpp::JsonCpp.
- Key CMake variables: CMAKE_CURRENT_SOURCE_DIR, JsonCpp_INCLUDE_DIRS, JsonCpp_LIBRARIES.
- Source/config inputs mentioned directly: main.cxx.

## Control Flow
- Starts by declaring the `TestFindJsonCpp CXX` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for JsonCpp before consumers are declared.
- Creates targets in sequence: test_jsoncpp_tgt, test_jsoncpp_var.
- Registers test entry points: test_jsoncpp_tgt, test_jsoncpp_var.

## Dependencies
- External package discovery depends on: JsonCpp.
- Linked/imported targets include: JsonCpp::JsonCpp.
- Local file dependencies referenced from this script: main.cxx.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_jsoncpp_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_jsoncpp_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindJsonCpp CXX`.
- Test registrations present: test_jsoncpp_tgt, test_jsoncpp_var.
- Build targets declared: test_jsoncpp_tgt, test_jsoncpp_var.
- Positive configuration requires `find_package` to resolve JsonCpp.
