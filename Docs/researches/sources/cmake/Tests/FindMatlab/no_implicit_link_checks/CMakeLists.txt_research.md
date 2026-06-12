# Research: sources/cmake/Tests/FindMatlab/no_implicit_link_checks/CMakeLists.txt

## Purpose
This file locates Matlab and wires the result into the test build.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, enable_testing, project, set, if, else, endif, message, find_package, matlab_add_mex.
- Imported targets or namespaces referenced: Matlab::mx, Matlab::mex, Matlab::MatlabEngine, Matlab::MatlabDataArray.
- Key CMake variables: MCR_ROOT, components, CMAKE_CURRENT_SOURCE_DIR, MATLAB_TEST_WRAPPER1_LINK_LIBRARIES, SEARCH_RESULT, PROJECT_NAME.

## Control Flow
- Starts by declaring the `no_implicit_links_checks` project context.
- Runs `find_package` for Matlab before consumers are declared.

## Dependencies
- External package discovery depends on: Matlab.
- Linked/imported targets include: Matlab::mx, Matlab::mex, Matlab::MatlabEngine, Matlab::MatlabDataArray.

## Integration Points
- The file integrates with the broader CMake test suite by being included or configured from the surrounding test directory.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `no_implicit_links_checks`.
- Positive configuration requires `find_package` to resolve Matlab.
