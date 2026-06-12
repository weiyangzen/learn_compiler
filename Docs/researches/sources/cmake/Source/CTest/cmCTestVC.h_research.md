# Research: sources/cmake/Source/CTest/cmCTestVC.h

## Purpose
Declares the abstract base class for CTest version-control handlers. The header captures the common process, revision, file-status, and XML-writing interfaces shared by every concrete VCS implementation.

## Important APIs/Data Structures
- Public lifecycle methods cover configuration (`SetCommandLineTool`, `SetSourceDirectory`), checkout/update entry points, nightly-time resolution, and XML/path-count reporting.
- `Revision` stores metadata for a commit or file revision, while `File` binds a `PathStatus` plus current/prior revision pointers for XML emission.
- Protected virtual hooks (`CleanupImpl`, `NoteOldRevision`, `UpdateImpl`, `NoteNewRevision`, `SetNewRevision`, `WriteXMLUpdates`) define the subclass customization surface.

## Control Flow
- Callers configure the base object and invoke `Update`, while subclasses supply VCS-specific behavior through the protected virtual methods.
- Shared helpers `ComputeCommandLine`, `RunChild`, `RunUpdateCommand`, and `WriteXMLEntry` keep process and XML behavior uniform across VCS backends.

## Dependencies
- Depends on `cmProcessTools`, `cmProcessOutput`, and generic C++/I/O types, with forward declarations for `cmCTest`, `cmMakefile`, and `cmXMLWriter`.

## Integration Points
- Serves as the interface boundary between `cmCTestUpdateCommand` and all concrete repository backends.

## Risks
- Because this is the common superclass, ABI or semantic changes here fan out to every VCS backend and to dashboard update reporting.
- Revision/file structs are exposed deeply enough that layout or meaning changes affect XML content and path counting.

## Test/Build Signals
- Primary signals are downstream: successful subclass updates, accurate `Update.xml` payloads, and meaningful path counts for updated/modified/conflicting files.
