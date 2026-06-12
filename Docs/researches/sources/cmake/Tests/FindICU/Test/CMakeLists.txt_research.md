# Research: sources/cmake/Tests/FindICU/Test/CMakeLists.txt

## Purpose
This file locates ICU and wires the result into the test build; defines build targets such as test_icu_tgt, test_icu_var.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, find_package, add_executable, target_link_libraries, add_test, target_include_directories.
- Imported targets or namespaces referenced: ICU::i18n, ICU::uc.
- Key CMake variables: ICU_INCLUDE_DIRS, ICU_LIBRARIES.
- Source/config inputs mentioned directly: main.cpp.

## Control Flow
- Starts by declaring the `TestFindICU LANGUAGES CXX` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for ICU before consumers are declared.
- Creates targets in sequence: test_icu_tgt, test_icu_var.
- Registers test entry points: test_icu_tgt, test_icu_var.

## Dependencies
- External package discovery depends on: ICU.
- Linked/imported targets include: ICU::i18n, ICU::uc.
- Local file dependencies referenced from this script: main.cpp.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_icu_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_icu_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindICU LANGUAGES CXX`.
- Test registrations present: test_icu_tgt, test_icu_var.
- Build targets declared: test_icu_tgt, test_icu_var.
- Positive configuration requires `find_package` to resolve ICU.
