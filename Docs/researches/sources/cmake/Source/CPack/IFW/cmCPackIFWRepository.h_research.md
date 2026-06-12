# Research: sources/cmake/Source/CPack/IFW/cmCPackIFWRepository.h

## Purpose
Declares the IFW repository configuration object used for embedded remote repositories and repository update operations.

## Important APIs/Data Structures
- `Action` enum distinguishes `None`, `Add`, `Remove`, and `Replace`.
- Public fields map directly to repository XML/config concepts: URL variants, enabled flag, credentials, display name, and internal repository name.
- `RepositoryUpdate` stores child repository actions to inject into update metadata.
- Main methods are `IsValid()`, `ConfigureFromOptions()`, `PatchUpdatesXml()`, and XML emitters.

## Control Flow
The design separates configuration parsing from XML emission and from post-processing of generated repository metadata. `Directory` anchors patch output inside the generator staging tree.

## Dependencies
Inherits from `cmCPackIFWCommon` and forward-declares `cmXMLWriter`.

## Integration Points
Instances are owned by `cmCPackIFWGenerator`, referenced by `cmCPackIFWInstaller` for remote repository config, and optionally used to patch repository update metadata after `repogen` runs.

## Risks
The API allows partially filled objects until `IsValid()` is checked. Because credentials and update URLs are plain strings, downstream failures are mostly runtime/environment issues rather than compile-time issues.

## Test/Build Signals
This header is an integration contract for IFW repository support. Behavior should be verified with generated XML and repository-update scenarios rather than unit compilation alone.
