# Research: sources/cmake/Tests/RunCMake/CheckModules/CheckIncludeFilesUnknownLanguage.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CheckModules`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: enable_language, include, check_include_files. Key variables: HAVE_UNKNOWN_ARGUMENT_H.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CheckModules/stddef.h;stdlib.h, sources/cmake/Tests/RunCMake/CheckModules/stddef.h, sources/cmake/Tests/RunCMake/CheckModules/stdlib.h. It depends on included helper modules from the same test family and on CMake built-in check modules. Sibling variants with the same stem: CheckIncludeFilesUnknownLanguage-result.txt, CheckIncludeFilesUnknownLanguage-stderr.txt.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CheckModules` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
assertions are wording- and path-sensitive, so harmless output churn can break the test.

## Test/Build Signals
Build/test signals come from commands such as enable_language, include, check_include_files. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CheckModules/stddef.h;stdlib.h, sources/cmake/Tests/RunCMake/CheckModules/stddef.h, sources/cmake/Tests/RunCMake/CheckModules/stdlib.h. File snapshot: enable_language(C) include(CheckIncludeFiles) check_include_files("stddef.h;stdlib.h" HAVE_UNKNOWN_ARGUMENT_H LANGUAGE FOOBAR)
