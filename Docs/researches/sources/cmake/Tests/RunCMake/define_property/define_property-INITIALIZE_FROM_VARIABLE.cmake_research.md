# Research: sources/cmake/Tests/RunCMake/define_property/define_property-INITIALIZE_FROM_VARIABLE.cmake

## Purpose
Scenario script for `define_property-INITIALIZE_FROM_VARIABLE` inside the `define_property` RunCMake suite. It encodes the setup or failure condition that the folder's driver expects CMake or CTest to evaluate.

## Important APIs/Data Structures
- Key CMake commands: enable_language, function, get_property, if, message, endif, endfunction, set, define_property, add_subdirectory, add_executable, assert_prop_eq.
- Local helper functions: assert_prop_eq, assert_prop_undef.

## Control Flow
- Evaluates top to bottom as a normal CMake script, so variable assignment order and command side effects define the observable behavior.
- Declares test or build graph nodes that are later driven by `cmake --build`, `ctest`, or install steps.

## Dependencies
- Depends on standard CMake script evaluation plus any modules, helper binaries, or generated files referenced by command arguments.
- Usually reached from sibling driver `RunCMakeTest.cmake` through a matching case name.

## Integration Points
- Integrated into the `define_property` regression suite via file naming and the surrounding RunCMake harness.
- Any files it reads or writes become part of the test oracle consumed by paired fixture files or check scripts.

## Risks
- These scripts are highly contract-driven: small message, policy, or variable-precedence changes can flip expected results.
- Platform conditionals and path-sensitive logic can make behavior diverge across generators and host OSes.

## Test/Build Signals
- Uses 12 distinct top-level CMake command names in this file.
- A dedicated script file in RunCMake usually means the case verifies parser, policy, or runtime behavior rather than only a return code.
