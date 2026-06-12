# Research: sources/cmake/Source/cmTargetLinkDirectoriesCommand.cxx

## Purpose
Implements `target_link_directories(...)`, normalizing directory strings and supporting `BEFORE` insertion.

## Important APIs/Data Structures
`TargetLinkDirectoriesImpl` derives from `cmTargetPropCommandBase`. `Join` converts paths to Unix slashes, resolves non-absolute/non-genex entries against the current source directory, and joins them into a semicolon list. Direct storage uses `cmTarget::InsertLinkDirectory`.

## Control Flow
The command enables only `PROCESS_BEFORE`. After base parsing, direct content is normalized through `Join` and inserted either at the front or back of the target's link-directory entries. Interface propagation is handled by the inherited base behavior for `INTERFACE_LINK_DIRECTORIES`.

## Dependencies
Depends on `cmGeneratorExpression`, `cmSystemTools`, `cmList`, `cmTarget`, and the shared parser base.

## Integration Points
Writes target link-directory usage requirements used later during link-line generation.

## Risks
Path rewriting is lossy with respect to original slash style, by design. Generator-expression detection is prefix-based, so unusual partially literal expressions must already be properly formed before they reach this file.

## Test/Build Signals
Tests should cover relative-path resolution, slash normalization, and `BEFORE` behavior. Build success depends on `cmTarget::InsertLinkDirectory` remaining stable.
