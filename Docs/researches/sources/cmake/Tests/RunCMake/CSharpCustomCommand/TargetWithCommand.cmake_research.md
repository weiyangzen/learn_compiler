# Research: sources/cmake/Tests/RunCMake/CSharpCustomCommand/TargetWithCommand.cmake

File profile: CMake script; 4 lines / 141 characters.
Suite context: `CSharpCustomCommand`. RunCMake coverage for custom commands and outputs in C# targets.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Representative data values: `Custom target with CSharp source`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
The main dependency is the surrounding `CSharpCustomCommand` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates through the `CSharpCustomCommand` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
The signal is whether CMake can configure or execute the script and preserve the encoded expectations.
