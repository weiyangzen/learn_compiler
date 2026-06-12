# Research: sources/cmake/Tests/FindOpenACC/CXXTest/CMakeLists.txt

## Purpose
This file locates OpenACC and wires the result into the test build; defines build targets such as UsesOpenACC, UsesOpenACCVars.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, set, find_package, add_executable, target_link_libraries, target_link_options, target_compile_options.
- Imported targets or namespaces referenced: OpenACC::OpenACC_CXX.
- Key CMake variables: OpenACC_CXX_OPTIONS.
- Source/config inputs mentioned directly: main.cxx.

## Control Flow
- Starts by declaring the `VerifyFindOpenAcc CXX` project context.
- Runs `find_package` for OpenACC before consumers are declared.
- Creates targets in sequence: UsesOpenACC, UsesOpenACCVars.

## Dependencies
- External package discovery depends on: OpenACC.
- Linked/imported targets include: OpenACC::OpenACC_CXX.
- Local file dependencies referenced from this script: main.cxx.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- Adjacent source files are built into `UsesOpenACC` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `VerifyFindOpenAcc CXX`.
- Build targets declared: UsesOpenACC, UsesOpenACCVars.
- Positive configuration requires `find_package` to resolve OpenACC.
