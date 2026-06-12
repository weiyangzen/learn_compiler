# Research: sources/cmake/Tests/RunCMake/FindPython/pseudo_emulator/CMakeLists.txt

## Purpose
This `CMakeLists.txt` is a minimal entry point for the `pseudo_emulator` RunCMake scenario. It configures the test project and usually defers most behavior to a same-directory scenario script.

## Important APIs/Data Structures
The relevant data structure is the literal golden text that the harness matches. Representative content includes `cmake_minimum_required(VERSION 3.22...4.1); project(PseudoEmulator LANGUAGES C); add_executable(pseudo_emulator pseudo_emulator.c)`.

## Control Flow
There is no executable control flow in the file itself; its line ordering matters because the harness treats this exact text as the expected external behavior of a paired scenario.

## Dependencies
The file depends on `CMP0072-OLD-stderr.txt`, `CMP0072-WARN-stderr.txt`, `CrossCompiling-BOTH.cmake`, `CrossCompiling-TARGET.cmake`, `InstallBeforeFramework-stderr.txt`, `GetAbs-stderr.txt`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindPython*` component, ABI, virtualenv, and cross-compiling tests; peer fixtures such as `CMP0072-OLD-stderr.txt`, `CMP0072-WARN-stderr.txt`, `CrossCompiling-BOTH.cmake`, `CrossCompiling-TARGET.cmake`.

## Risks
Key risks: the fixture relies on neighboring tests interpreting its content exactly as intended.

## Test/Build Signals
Test and build signals: the surrounding harness provides the real pass/fail check.
