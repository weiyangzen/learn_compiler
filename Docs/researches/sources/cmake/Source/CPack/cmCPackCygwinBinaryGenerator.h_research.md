# Research: sources/cmake/Source/CPack/cmCPackCygwinBinaryGenerator.h

## Purpose
Declares the Cygwin binary archive generator specialization.

## Important APIs/Data Structures
- Overrides `InitializeInternal()`, `PackageFiles()`, and `GetOutputExtension()`.
- Stores a mutable `OutputExtension` string assembled from the patch number.

## Control Flow
The header shows a thin subclass that adds Cygwin-specific naming and manifest behavior on top of the generic archive generator.

## Dependencies
Inherits from `cmCPackArchiveGenerator`.

## Integration Points
Part of the Cygwin packaging path; relies on the archive base for actual tarball creation.

## Risks
Because the extension is built dynamically, callers that assume a fixed suffix would be wrong. Most behavior remains inherited, so subtle base-class changes affect this subclass too.

## Test/Build Signals
Compile-time signal is small; integration tests should exercise naming and manifest generation.
