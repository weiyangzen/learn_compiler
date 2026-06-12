# Research: sources/cmake/Tests/RunCMake/export/FindDependencyExportFetchContent.cmake

## Purpose
Scenario script for `FindDependencyExportFetchContent` inside the `export` RunCMake suite. It encodes the setup or failure condition that the folder's driver expects CMake or CTest to evaluate.

## Important APIs/Data Structures
- Key CMake commands: set, enable_language, find_package, add_library, target_link_libraries, set_target_properties, install, export.
- No local helper functions are defined in this file.

## Control Flow
- Evaluates top to bottom as a normal CMake script, so variable assignment order and command side effects define the observable behavior.

## Dependencies
- Depends on standard CMake script evaluation plus any modules, helper binaries, or generated files referenced by command arguments.
- Usually reached from sibling driver `RunCMakeTest.cmake` through a matching case name.

## Integration Points
- Integrated into the `export` regression suite via file naming and the surrounding RunCMake harness.
- Any files it reads or writes become part of the test oracle consumed by paired fixture files or check scripts.

## Risks
- These scripts are highly contract-driven: small message, policy, or variable-precedence changes can flip expected results.
- Platform conditionals and path-sensitive logic can make behavior diverge across generators and host OSes.

## Test/Build Signals
- Uses 8 distinct top-level CMake command names in this file.
- A dedicated script file in RunCMake usually means the case verifies parser, policy, or runtime behavior rather than only a return code.
