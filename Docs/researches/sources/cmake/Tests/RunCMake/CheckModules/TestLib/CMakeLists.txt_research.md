# Research: sources/cmake/Tests/RunCMake/CheckModules/TestLib/CMakeLists.txt

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `TestLib`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: project, add_library, set_target_properties.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CheckModules/TestLib/mySharedLibrary TestLib.c.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CheckModules/TestLib` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
The main risk is brittleness: small generator, policy, or diagnostic changes can invalidate the scenario without changing the intended feature semantics.

## Test/Build Signals
Build/test signals come from commands such as project, add_library, set_target_properties. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CheckModules/TestLib/mySharedLibrary TestLib.c. File snapshot: project(TestLib C) add_library(mySharedLibrary TestLib.c) set_target_properties(mySharedLibrary PROPERTIES ARCHIVE_OUTPUT_DIRECTORY $<1:lib>)
