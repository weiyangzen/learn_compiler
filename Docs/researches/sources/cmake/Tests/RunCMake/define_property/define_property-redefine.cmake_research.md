# Research: sources/cmake/Tests/RunCMake/define_property/define_property-redefine.cmake

## Purpose
Scenario script for `define_property-redefine` inside the `define_property` RunCMake suite. It encodes the setup or failure condition that the folder's driver expects CMake or CTest to evaluate.

## Important APIs/Data Structures
- Key CMake commands: function, if, message, endif, elseif, endfunction, get_property, verify_value, define_property, assert_tgt_prop_attrib_eq, assert_dir_prop_attrib_eq.
- Local helper functions: verify_value, assert_tgt_prop_attrib_eq, assert_dir_prop_attrib_eq.

## Control Flow
- Evaluates top to bottom as a normal CMake script, so variable assignment order and command side effects define the observable behavior.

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
- Uses 11 distinct top-level CMake command names in this file.
- A dedicated script file in RunCMake usually means the case verifies parser, policy, or runtime behavior rather than only a return code.
