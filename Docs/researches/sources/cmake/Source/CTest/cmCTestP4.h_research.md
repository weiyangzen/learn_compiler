# Research: sources/cmake/Source/CTest/cmCTestP4.h

## Purpose
This header declares the Perforce implementation of CTest's global version-control abstraction. It defines the small amount of persistent state and the override surface required to integrate `p4` with CTest update reporting.

## Important APIs/Data Structures
- `cmCTestP4 : public cmCTestGlobalVC` is the main type.
- `User` stores Perforce user metadata: username, display name, email, and access time.
- Persistent members include `ChangeLists`, `Users`, and `P4Options`.
- The override set is `NoteOldRevision`, `NoteNewRevision`, `UpdateImpl`, `LoadRevisions`, and `LoadModifications`.
- Private helpers are `GetUserData`, `SetP4Options`, `GetWorkingRevision`, and `UpdateCustom`.
- Forward-declared parser helpers are nested classes, keeping output-format logic local to the implementation.

## Control Flow
- The declared overrides fit the standard VC lifecycle: note current revision, update workspace, note resulting revision, then enumerate revisions and local modifications.
- `UpdateCustom` exists as an alternate execution path when scripts want to fully specify the Perforce update command.

## Dependencies
- Relies on `cmCTestGlobalVC` for common revision/change storage and output generation.
- Needs `cmCTest` and `cmMakefile` at construction because configuration is sourced from the active dashboard script context.

## Integration Points
- Instantiated by the update subsystem when CTest detects or is configured for a Perforce workspace.
- Nested parser classes are friends so they can populate private state while streaming command output.
- The user cache allows change-log enrichment without exposing additional APIs to the rest of CTest.

## Risks
- The design assumes the implementation can map all required semantics into the generic global-VC interface; Perforce-specific edge cases must be normalized there.
- State caches such as `Users` and `P4Options` are private and mutable, so command ordering matters if the environment or makefile changes mid-run.

## Test/Build Signals
- The override set mirrors the generic VC lifecycle, which makes it straightforward to test through `ctest_update`.
- The presence of explicit parser helper classes indicates that most behavior is driven by command-output fixtures rather than pure logic-only unit tests.
