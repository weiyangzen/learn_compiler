# Research: sources/cmake/Tests/RunCMake/CSharpCustomCommand/CMakeLists.txt

File profile: nested CMake project file; 3 lines / 100 characters.
Suite context: `CSharpCustomCommand`. RunCMake coverage for custom commands and outputs in C# targets.

## Purpose
This project file defines the minimal build graph needed by the `CSharpCustomCommand` RunCMake scenario. It wires targets, properties, and package or test metadata so the harness can configure a reproducible fixture tree.

## Important APIs/Data Structures
Key commands: `include()`. Included modules: `${RunCMake_TEST}.cmake`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
Direct script dependencies include `${RunCMake_TEST}.cmake`.

## Integration Points
The file is consumed indirectly through `CSharpCustomCommand` verification logic, usually by comparison against generated stdout/stderr or package metadata. Its path `sources/cmake/Tests/RunCMake/CSharpCustomCommand/CMakeLists.txt` is part of the test contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `include()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
