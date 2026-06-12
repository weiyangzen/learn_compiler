# Research: sources/cmake/Source/CTest/cmCTestBZR.h

## Purpose
Declares the Bazaar-specific `cmCTestGlobalVC` subclass used by CTest's update step.

## Important APIs/Data Structures
- Inherits from `cmCTestGlobalVC`.
- Overrides the internal VC hooks `NoteOldRevision()`, `NoteNewRevision()`, `UpdateImpl()`, `LoadModifications()`, and `LoadRevisions()`.
- Stores repository `URL`.
- Declares `LoadInfo()` and parser helper classes `InfoParser`, `LogParser`, `RevnoParser`, `StatusParser`, and `UpdateParser`.
- Uses friend declarations so parser helpers can mutate private state.

## Control Flow
The header outlines a typical global-VC lifecycle: detect the current revision, perform the update, then gather modifications and revision metadata. The parser-class layout shows that Bazaar support depends heavily on process-output interpretation rather than library bindings.

## Dependencies
- `cmCTestGlobalVC` base API.
- Forward declarations for `cmCTest` and `cmMakefile`.
- Standard stream/string support.

## Integration Points
- Plugs into CTest's source-control abstraction and update dashboard pipeline.
- Parser helpers are tightly coupled to inherited state and logging from the base VC classes.

## Risks
- The friend-heavy parser design increases private-state coupling and makes refactoring harder.
- A single stored `URL` is central to update and log commands; if `LoadInfo()` fails, downstream operations degrade together.

## Test/Build Signals
Header validation depends on compatibility with the VC base interface. Runtime tests should verify that the overridden hooks are invoked in the expected CTest update sequence and that Bazaar repositories with local changes and remote updates are represented correctly.
