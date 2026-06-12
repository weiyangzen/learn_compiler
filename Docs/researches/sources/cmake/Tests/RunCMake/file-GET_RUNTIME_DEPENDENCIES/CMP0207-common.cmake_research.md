# Research: sources/cmake/Tests/RunCMake/file-GET_RUNTIME_DEPENDENCIES/CMP0207-common.cmake

## Purpose
Scenario script for `CMP0207-common` inside the `file-GET_RUNTIME_DEPENDENCIES` RunCMake suite. It encodes the setup or failure condition that the folder's driver expects CMake or CTest to evaluate.

## Important APIs/Data Structures
- Key CMake commands: enable_language, file, test, add_subdirectory, add_executable, target_link_libraries, install, function, if, list, endif, set.
- Local helper functions: check_installed_lib.

## Control Flow
- Evaluates top to bottom as a normal CMake script, so variable assignment order and command side effects define the observable behavior.
- Declares test or build graph nodes that are later driven by `cmake --build`, `ctest`, or install steps.

## Dependencies
- Depends on standard CMake script evaluation plus any modules, helper binaries, or generated files referenced by command arguments.
- Usually reached from sibling driver `RunCMakeTest.cmake` through a matching case name.

## Integration Points
- Integrated into the `file-GET_RUNTIME_DEPENDENCIES` regression suite via file naming and the surrounding RunCMake harness.
- Any files it reads or writes become part of the test oracle consumed by paired fixture files or check scripts.

## Risks
- These scripts are highly contract-driven: small message, policy, or variable-precedence changes can flip expected results.
- Platform conditionals and path-sensitive logic can make behavior diverge across generators and host OSes.

## Test/Build Signals
- Uses 15 distinct top-level CMake command names in this file.
- A dedicated script file in RunCMake usually means the case verifies parser, policy, or runtime behavior rather than only a return code.
