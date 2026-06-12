# Research: sources/cmake/Tests/RunCMake/CSharpReferenceImport/ImportLib.cmake

File profile: CMake script; 45 lines / 1158 characters.
Suite context: `CSharpReferenceImport`. RunCMake coverage for importing native, managed, and mixed C++/CLI reference libraries into C#-related builds.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `message()`. Representative data values: `export information missing`, `pure`, `safe`, `${exportNameSpace}:`, `${exportFileName}`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
The main dependency is the surrounding `CSharpReferenceImport` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates through the `CSharpReferenceImport` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `message()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
