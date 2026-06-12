# Research: sources/cmake/Source/cmTest.h

## Purpose
Declares `cmTest`, the configure-time object representing one test known to CMake/CTest.

## Important APIs/Data Structures
Exposes setters/getters for the test name and command, property APIs, `GetBacktrace`, `GetOldStyle`/`SetOldStyle`, policy accessors for `CMP0158` and `CMP0178`, and `GetCommandExpandLists`/`SetCommandExpandLists`.

## Control Flow
The header frames the object as mutable during configure, then read later by generators. The stored policy and backtrace accessors show that script emission is meant to preserve creation context.

## Dependencies
Depends on `cmListFileCache`, `cmPolicies`, `cmPropertyMap`, `cmValue`, and `cmMakefile`.

## Integration Points
Used by test-creation commands and by `cmTestGenerator` for output generation.

## Risks
The API is straightforward, but policy state embedded in the object can create subtle behavior differences between tests created in different directories or policy scopes.

## Test/Build Signals
Compile-time inclusion and generator/test command interoperability are the main signals. Runtime tests should exercise property and command expansion flags.
