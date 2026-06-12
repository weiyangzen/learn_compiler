# Research: sources/cmake/Source/CTest/cmCTestGlobalVC.h

## Purpose
Declares the shared base class for version-control systems that report repository-global revisions instead of per-directory revision numbers.

## Important APIs/Data Structures
Important declared types are `Change`, `Directory`, `Dirs`, `OldRevision`, `NewRevision`, `PriorRev`, and `Revisions`. The class overrides `WriteXMLUpdates` from `cmCTestVC` and declares protected extension points `LocalPath`, `DoRevision`, `DoModification`, `LoadModifications`, `LoadRevisions`, `WriteXMLGlobal`, and `WriteXMLDirectory`.

## Control Flow
The header encodes a template method pattern: subclasses gather revisions and local modifications, feed them through `DoRevision`/`DoModification`, and let the base implementation handle common XML aggregation. `SetNewRevision` exists as a controlled hook for external callers that already know the final revision.

## Dependencies
It depends on `cmCTestVC.h` plus standard containers for maps, lists, and vectors. `cmCTest`, `cmMakefile`, and `cmXMLWriter` are forward declared.

## Integration Points
This class is the shared midpoint between repository-specific command execution and repository-agnostic update XML emission. Both `cmCTestGIT` and `cmCTestHG` derive from it in the current subset.

## Risks
The design assumes directory-keyed file aggregation and pointer-linked revision history, which is efficient but not strongly encapsulated. Any new backend with nonstandard path normalization or revision identity rules may need to override more than the obvious hooks.

## Test/Build Signals
Compile-time signals are virtual override compatibility with `cmCTestVC`. Runtime signals appear in generated update XML and in handler logs showing revision discovery progress.
