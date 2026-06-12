# Research: sources/cmake/Source/CTest/cmCTestGIT.h

## Purpose
Declares the Git specialization of the global-version-control update backend.

## Important APIs/Data Structures
`cmCTestGIT` inherits from `cmCTestGlobalVC` and overrides revision-noting, update, revision loading, and modification loading hooks. It stores `CurrentGitVersion` to gate submodule feature support and forward-declares nested parser helper classes used by the implementation.

## Control Flow
The header shows a class split between public construction/destruction and private override points consumed by the surrounding update framework. The presence of `UpdateByFetchAndReset()`, `UpdateByCustom()`, and repository path helpers indicates multiple internal update strategies before control returns to the base XML aggregation logic.

## Dependencies
Requires `cmCTestGlobalVC` and basic string/stream types. `cmCTest` and `cmMakefile` are forward declared because the constructor is part of the broader update-handler factory flow.

## Integration Points
This type is selected when CTest needs to operate against a Git checkout. It fits into the same `cmCTestVC`/`cmCTestGlobalVC` interface used by other VCS backends, allowing higher layers to stay repository-agnostic.

## Risks
Most behavior is hidden behind parser helper classes and override hooks, so subtle changes in git output format can force corresponding header-level API growth. The version cache also means feature detection is centralized and easy to misuse if new git-dependent behaviors are added inconsistently.

## Test/Build Signals
Compile-time signals are standard virtual override compatibility and nested parser visibility. Runtime validation depends on exercising both update and revision-parsing paths against real repositories.
