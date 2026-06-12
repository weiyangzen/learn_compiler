# Research: sources/cmake/Tests/RunCMake/VS10ProjectUseDebugLibraries/CMP0091-OLD.cmake

## Purpose
This CMake fixture defines the `CMP0091-OLD` scenario in `VS10ProjectUseDebugLibraries`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: cmake_policy, include. Notable variables/properties: SET, CMP0091, OLD, CMP0162, NEW, NO_POLICY_SCOPE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: Default-CMP0162-NEW.cmake, CMP0091-OLD-check.cmake, CMP0091-OLD-stderr.txt Nearest harness: `sources/cmake/Tests/RunCMake/VS10ProjectUseDebugLibraries/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: cmake_policy, include Local companions: Default-CMP0162-NEW.cmake, CMP0091-OLD-check.cmake, CMP0091-OLD-stderr.txt File snapshot: cmake_policy(SET CMP0091 OLD) include(Default-CMP0162-NEW.cmake NO_POLICY_SCOPE)
