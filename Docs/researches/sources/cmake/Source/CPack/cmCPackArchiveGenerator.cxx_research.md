# Research: sources/cmake/Source/CPack/cmCPackArchiveGenerator.cxx

## Purpose
Implements the generic libarchive-based CPack generator used for many archive formats and as the base for some specialized generators.

## Important APIs/Data Structures
- Factory methods create configured generators for `7z`, `tar.*`, and `zip` compression variants.
- `Deduplicator` tracks duplicate files, folders, and symlinks when multiple components are merged into one archive.
- `InitializeInternal()` optionally overrides the output extension.
- `PackageFiles()`, `PackageComponents()`, and `PackageComponentsAllInOne()` drive the three main archive modes.
- `addOneComponentToArchive()` stages one component’s installed files into an open `cmArchiveWrite`.

## Control Flow
Packaging chooses between non-component mode, one-package component mode, and split component/group mode. For component archives, the generator opens one archive per target package and adds files from each component, optionally deduplicating overlapping paths. For non-component archives it simply iterates the staged file list relative to `toplevel`. Archive creation uses a macro to open the output stream, emit any header, configure UID/GID/compression/threads/encoding, and validate writer state.

## Dependencies
Uses `cmArchiveWrite`, the generic CPack component/group model, `cmWorkingDirectory` for staging-root-relative addition, and extensive filesystem helpers.

## Integration Points
Consumes `CPACK_ARCHIVE_*` options for naming, component packaging, UID/GID, thread count, compression level, and encoding, plus general component packaging policy from the base generator.

## Risks
Deduplication is path-based and distinguishes only identical-vs-different payloads, so overlapping component outputs can fail late. The macro-based archive open path centralizes error handling but also hides control flow. Component packaging semantics depend on staging layout and `CPACK_COMPONENT_INCLUDE_TOPLEVEL_DIRECTORY`.

## Test/Build Signals
High-value integration tests include duplicate file collisions, symlink handling, per-group/per-component/all-in-one packaging, custom file extensions, and archive metadata options such as UID/GID and encoding.
