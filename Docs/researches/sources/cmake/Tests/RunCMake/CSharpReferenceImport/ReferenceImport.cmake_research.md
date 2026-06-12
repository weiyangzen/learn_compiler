# Research: sources/cmake/Tests/RunCMake/CSharpReferenceImport/ReferenceImport.cmake

File profile: CMake script; 88 lines / 2637 characters.
Suite context: `CSharpReferenceImport`. RunCMake coverage for importing native, managed, and mixed C++/CLI reference libraries into C#-related builds.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `include()`, `message()`, `set()`, `target_link_libraries()`. Included modules: `${exportFileName}`. Representative data values: `export information missing`, `${exportFileName}`, `exportFileNameCSharp does not exist: ${exportFileName}`, `${exportNameSpace}:${exportTargetName}CSharp`, `${exportNameSpace}:${exportTargetName}Native`, `${exportNameSpace}:${exportTargetName}Mixed`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks. It iterates over components or expected files with `foreach()` loops.

## Dependencies
Direct script dependencies include `${exportFileName}`.

## Integration Points
It integrates through the `CSharpReferenceImport` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `include()`, `message()`, `set()`, `target_link_libraries()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
