# Research: sources/cmake/Source/CTest/cmCTestHG.h

## Purpose
Declares the Mercurial specialization of the global version-control update backend.

## Important APIs/Data Structures
`cmCTestHG` inherits from `cmCTestGlobalVC` and overrides working-revision capture, update execution, revision loading, and modification loading. The header also exposes nested parser helper names: `IdentifyParser`, `LogParser`, and `StatusParser`.

## Control Flow
The declared override set mirrors the Git backend but without extra version-detection helpers, indicating a simpler command strategy. Construction/destruction are public for factory use, while repository-specific behavior stays private behind the virtual hooks.

## Dependencies
Requires `cmCTestGlobalVC.h` plus basic string/stream types, with `cmCTest` and `cmMakefile` forward declared.

## Integration Points
The type fits into the same update-handler factory and XML pipeline as other VCS backends, giving CTest a Mercurial-specific execution path while reusing global revision aggregation.

## Risks
Because parser helpers are only named here and defined in the implementation, any change in Mercurial output assumptions will likely require coordinated updates across multiple private helpers. The class also relies on the base model that all relevant state can be expressed as global revisions plus file actions.

## Test/Build Signals
Header-level validation is mostly virtual override compatibility. End-to-end update tests against a Mercurial repository are needed to validate semantics.
