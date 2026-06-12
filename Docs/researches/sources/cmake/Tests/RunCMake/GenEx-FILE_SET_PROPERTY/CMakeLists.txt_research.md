# Research: sources/cmake/Tests/RunCMake/GenEx-FILE_SET_PROPERTY/CMakeLists.txt

## Purpose
This `CMakeLists.txt` is a minimal entry point for the `GenEx-FILE_SET_PROPERTY` RunCMake scenario. It configures the test project and usually defers most behavior to a same-directory scenario script.

## Important APIs/Data Structures
The relevant data structure is the literal golden text that the harness matches. Representative content includes `cmake_minimum_required(VERSION 4.0...4.3); project(${RunCMake_TEST} NONE); include(${RunCMake_TEST}.cmake)`.

## Control Flow
There is no executable control flow in the file itself; its line ordering matters because the harness treats this exact text as the expected external behavior of a paired scenario.

## Dependencies
The file depends on `CMP0072-OLD-stderr.txt`, `CMP0072-WARN-stderr.txt`, `InstallBeforeFramework-stderr.txt`, `GetAbs-stderr.txt`, `NoSystem-stderr.txt`, `add_custom_command-stderr.txt`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with generator-expression validation through RunCMake; peer fixtures such as `CMP0072-OLD-stderr.txt`, `CMP0072-WARN-stderr.txt`, `InstallBeforeFramework-stderr.txt`, `GetAbs-stderr.txt`.

## Risks
Key risks: the fixture relies on neighboring tests interpreting its content exactly as intended.

## Test/Build Signals
Test and build signals: the surrounding harness provides the real pass/fail check.
