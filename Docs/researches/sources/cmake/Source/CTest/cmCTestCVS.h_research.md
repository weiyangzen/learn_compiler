# Research: sources/cmake/Source/CTest/cmCTestCVS.h

## Purpose
Declares the CVS-specific `cmCTestVC` subclass used for update and revision reporting.

## Important APIs/Data Structures
- Inherits from `cmCTestVC`.
- Overrides `UpdateImpl()` and `WriteXMLUpdates(cmXMLWriter&)`.
- Declares nested `Directory` as `std::map<std::string, PathStatus>` and member `Dirs` as a map of directories to file-status maps.
- Declares helper methods `ComputeBranchFlag`, `LoadRevisions`, and `WriteXMLDirectory`.
- Declares parser helpers `LogParser` and `UpdateParser` with friend access.

## Control Flow
The header shows a two-step design: perform/update parse into `Dirs`, then render XML by walking directory buckets and consulting CVS logs for revision details.

## Dependencies
- `cmCTestVC` base API, `cmXMLWriter`, and standard map/vector/string types.
- Forward declarations for `cmCTest` and `cmMakefile`.

## Integration Points
- Fits directly into CTest's version-control abstraction and XML update reporting flow.
- `Dirs` is the key shared structure between update parsing and XML emission.

## Risks
- Friend parser classes tightly couple output parsing to private storage layout.
- The directory/file nested map structure may preserve CVS semantics but can be cumbersome if broader VC abstractions evolve.

## Test/Build Signals
Compilation depends on stable `cmCTestVC` interfaces. Runtime validation should confirm that `Dirs` is populated and consumed correctly across update parsing and XML emission, especially for multi-directory updates.
