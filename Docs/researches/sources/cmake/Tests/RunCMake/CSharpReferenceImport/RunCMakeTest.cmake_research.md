# Research: sources/cmake/Tests/RunCMake/CSharpReferenceImport/RunCMakeTest.cmake

File profile: CMake script; 41 lines / 1572 characters.
Suite context: `CSharpReferenceImport`. RunCMake coverage for importing native, managed, and mixed C++/CLI reference libraries into C#-related builds.

## Purpose
This script is the suite driver for `CSharpReferenceImport`. It sets up temporary build trees and invokes `run_cmake()` or `run_cmake_command()` for each focused scenario.

## Important APIs/Data Structures
Key commands: `file()`, `include()`, `run_cmake()`, `run_cmake_command()`, `set()`. Included modules: `RunCMake`. Representative data values: `${RunCMake_BINARY_DIR}/module.cmake`, `ex`, `ImportLib`, `-DexportNameSpace:INTERNAL=${exportNameSpace}`, `-DexportTargetName:INTERNAL=${exportTargetName}`, `${exportFileName}`.

## Control Flow
The main execution path dispatches named scenarios through the RunCMake harness.

## Dependencies
Direct script dependencies include `RunCMake`.

## Integration Points
This is the top integration point for the suite: CMake's RunCMake infrastructure loads it to enumerate scenarios, create scratch directories, and capture stdout/stderr baselines.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `file()`, `include()`, `run_cmake()`, `run_cmake_command()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
