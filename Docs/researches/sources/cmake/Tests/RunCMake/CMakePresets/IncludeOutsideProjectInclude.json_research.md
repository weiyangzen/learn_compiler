# Research: sources/cmake/Tests/RunCMake/CMakePresets/IncludeOutsideProjectInclude.json

## Purpose
This JSON fixture feeds a preset/include scenario under `/home/sansha-2/Github/learn_compiler/sources/cmake/Tests/RunCMake/CMakePresets`. Its purpose is to provide raw declarative input that the sibling `.cmake` driver copies or references when exercising CMake preset file discovery and schema validation.

## Important APIs/Data Structures
The important data structure is the JSON object model itself: root keys, preset arrays, include paths, and any versioned schema fields. The file’s fields are the contract consumed by the preset parser rather than by imperative logic.

## Control Flow
Control flow is external: a sibling RunCMake scenario places this file into a temporary source tree and invokes CMake against it, after which golden stderr/stdout/result fixtures validate parser behavior.

## Dependencies
Dependencies are the sibling `.cmake` driver, preset harness files such as `RunCMakeTest.cmake`, and any paired golden output fixtures in the same directory.

## Integration Points
Integration points are file-based include resolution and schema parsing inside the preset test harness.

## Risks
Risks center on schema-version drift, path resolution differences, and silent changes in parser diagnostics when the JSON remains syntactically valid but semantically changes meaning.

## Test/Build Signals
Test/build signals come from whether CMake accepts or rejects the JSON and from the exact diagnostics captured by paired result/stdout/stderr fixtures.
