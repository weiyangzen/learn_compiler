# Research: sources/cmake/Tests/RunCMake/VsNugetPackageRestore/vs-nuget-package-restore-wrong-stderr.txt

## Purpose
Checked-in expected harness output for one NuGet restore command variant. This fixture lets RunCMake compare actual CLI behavior against a stable textual expectation.

## Important APIs/Data Structures
The file is plain text rather than executable code. Its effective data structure is the literal expected output stream recorded by the RunCMake framework.

## Control Flow
There is no control flow in the file itself; the harness reads it after running the named command and performs a textual comparison.

## Dependencies
Depends on the naming convention used by `run_cmake_command` in `RunCMakeTest.cmake` and on the exact wording emitted by CMake/Visual Studio for the scenario under test.

## Integration Points
Bound to the command variant encoded in the filename, for example `off` or `wrong`, and consumed automatically by the RunCMake result matcher.

## Risks
Text fixtures are brittle: even formatting-only diagnostic changes can require updates. This file currently contains 1 line(s), so small wording shifts are enough to flip the test.

## Test/Build Signals
Its presence indicates that the corresponding command is expected to produce a specific result channel. The recorded payload is short and diagnostic-focused: `^Usage: cmake --build <dir> +\[options\] \[-- \[native-options\]\]`
