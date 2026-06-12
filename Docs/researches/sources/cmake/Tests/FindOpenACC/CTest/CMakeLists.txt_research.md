# Research: sources/cmake/Tests/FindOpenACC/CTest/CMakeLists.txt

## Purpose
This file locates OpenACC and wires the result into the test build; defines build targets such as UsesOpenACC, UsesOpenACCVars.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, set, find_package, add_executable, target_link_libraries, target_link_options, target_compile_options.
- Imported targets or namespaces referenced: OpenACC::OpenACC_C.
- Key CMake variables: OpenACC_C_OPTIONS.
- Source/config inputs mentioned directly: main.c.

## Control Flow
- Starts by declaring the `VerifyFindOpenAcc C` project context.
- Runs `find_package` for OpenACC before consumers are declared.
- Creates targets in sequence: UsesOpenACC, UsesOpenACCVars.

## Dependencies
- External package discovery depends on: OpenACC.
- Linked/imported targets include: OpenACC::OpenACC_C.
- Local file dependencies referenced from this script: main.c.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- Adjacent source files are built into `UsesOpenACC` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `VerifyFindOpenAcc C`.
- Build targets declared: UsesOpenACC, UsesOpenACCVars.
- Positive configuration requires `find_package` to resolve OpenACC.
