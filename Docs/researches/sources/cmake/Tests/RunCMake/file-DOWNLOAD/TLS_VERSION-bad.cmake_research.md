# Research: sources/cmake/Tests/RunCMake/file-DOWNLOAD/TLS_VERSION-bad.cmake

## Purpose
Scenario script for `TLS_VERSION-bad` inside the `file-DOWNLOAD` RunCMake suite. It encodes the setup or failure condition that the folder's driver expects CMake or CTest to evaluate.

## Important APIs/Data Structures
- Key CMake commands: function, file, message, if, endif, endfunction, set, else, unset, download.
- Local helper functions: download.

## Control Flow
- Evaluates top to bottom as a normal CMake script, so variable assignment order and command side effects define the observable behavior.

## Dependencies
- Depends on standard CMake script evaluation plus any modules, helper binaries, or generated files referenced by command arguments.
- Usually reached from sibling driver `RunCMakeTest.cmake` through a matching case name.

## Integration Points
- Integrated into the `file-DOWNLOAD` regression suite via file naming and the surrounding RunCMake harness.
- Any files it reads or writes become part of the test oracle consumed by paired fixture files or check scripts.

## Risks
- These scripts are highly contract-driven: small message, policy, or variable-precedence changes can flip expected results.
- Platform conditionals and path-sensitive logic can make behavior diverge across generators and host OSes.

## Test/Build Signals
- Uses 10 distinct top-level CMake command names in this file.
- A dedicated script file in RunCMake usually means the case verifies parser, policy, or runtime behavior rather than only a return code.
