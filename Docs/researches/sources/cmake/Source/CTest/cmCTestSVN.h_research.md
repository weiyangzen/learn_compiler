# Research: sources/cmake/Source/CTest/cmCTestSVN.h

## Purpose
This header declares the Subversion specialization of CTest's global version-control integration.

## Important APIs/Data Structures
- `cmCTestSVN : public cmCTestGlobalVC` is the main type.
- `SVNInfo` models one checkout root or external and provides `BuildLocalPath` for converting repository paths back into local paths.
- `Repositories` stores all known repositories in a stable-address `std::list`, with `RootInfo` pointing to the main one.
- Override surface includes `CleanupImpl`, `NoteOldRevision`, `NoteNewRevision`, `UpdateImpl`, `LoadModifications`, `LoadRevisions`, and `WriteXMLGlobal`.
- Helpers include `RunSVNCommand`, `LoadInfo`, `LoadRepositories`, `GuessBase`, `DoRevisionSVN`, and the per-repository `LoadRevisions(SVNInfo&)`.
- Nested parser declarations keep output-format logic encapsulated.

## Control Flow
- The declared methods reflect the full SVN lifecycle: discover repositories, record old revisions, update, record new revisions, enumerate updated revisions, collect local modifications, and emit XML metadata.

## Dependencies
- Depends on `cmCTestGlobalVC`, `cmCTest`, `cmMakefile`, XML writer support, and standard containers.
- Uses a nested `Revision` type to tie a base revision record back to the originating `SVNInfo`.

## Integration Points
- Called by the update stage when working against a Subversion checkout.
- Friend declarations allow parser helpers to populate repository state and call private conversion helpers without widening the public API.

## Risks
- Pointer stability for `RootInfo` relies on the `std::list` storage choice; changing that container would be semantically significant.
- Repository/external modeling is richer than simpler VC backends, so invariants around `Base`, `Root`, and `LocalPath` matter.

## Test/Build Signals
- The explicit repository and external concepts suggest targeted regression coverage around nested or external SVN working copies.
