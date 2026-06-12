# Research: sources/cmake/Source/CTest/cmCTestGlobalVC.cxx

## Purpose
Implements shared revision and file-aggregation logic for globally versioned repositories such as Git and Mercurial before XML update reports are written.

## Important APIs/Data Structures
Core methods are `DoRevision(...)`, `DoModification(...)`, `WriteXMLUpdates(...)`, `WriteXMLDirectory(...)`, `WriteXMLGlobal(...)`, `LocalPath(...)`, and `SetNewRevision(...)`. The key state is `Dirs`, which groups changed files by directory and stores current/prior revision pointers inherited from `cmCTestVC`.

## Control Flow
`WriteXMLUpdates()` drives the process: it logs progress, calls repository-specific `LoadRevisions()` and `LoadModifications()`, writes global revision metadata, then emits one XML directory block per populated entry in `Dirs`. `DoRevision()` is called by repository parsers to append a revision, associate changed files with that revision, and preserve the prior revision snapshot. `DoModification()` marks local worktree modifications when no explicit revision record exists.

## Dependencies
This file depends on the `cmCTestVC` base class hierarchy, `cmCTest` logging, `cmXMLWriter`, and path splitting utilities from `cmSystemTools`.

## Integration Points
Git and Mercurial backends subclass this file’s interface and supply `LoadRevisions()`/`LoadModifications()`. The resulting directory/file state is then serialized through `cmCTestVC::WriteXMLEntry`, so this file is the bridge between raw VCS parsing and dashboard XML generation.

## Risks
File state stores pointers to revisions owned in a list, so lifecycle assumptions matter. The code also assumes a globally versioned model where one revision can describe files anywhere in the tree; a backend with different semantics would not fit cleanly.

## Test/Build Signals
Validation comes from update XML containing correct `Revision`, `PriorRevision`, directory blocks, and per-file revision associations. Build coupling is moderate because this file relies on inherited `Revision`, `File`, and XML helper contracts.
