# Research: sources/cmake/Source/CPack/cmCPackCygwinBinaryGenerator.cxx

## Purpose
Implements the Cygwin binary package variant on top of the archive generator.

## Important APIs/Data Structures
- Constructor fixes compression/format to bzip2 `paxr`.
- `InitializeInternal()` defaults install prefix to `/usr` and disables top-level directory wrapping.
- `PackageFiles()` generates a `MANIFEST` file inside `/usr/share/doc/<package>/MANIFEST`, appends it to the staged file list, then delegates archive creation.
- `GetOutputExtension()` appends `-<patch>.tar.bz2`, defaulting patch number to `1`.

## Control Flow
Before archiving, the generator lowercases `<name>-<version>`, computes the manifest path, writes one line per staged file relative to the temp directory plus the manifest path itself, adds the manifest to `files`, and then calls the archive base implementation.

## Dependencies
Inherits almost all packaging behavior from `cmCPackArchiveGenerator`; uses CPack core types and filesystem helpers for naming and manifest creation.

## Integration Points
Consumes `CPACK_CYGWIN_PATCH_NUMBER` and generic package naming/temp-directory options. Produces a Cygwin-style binary tarball with an embedded manifest.

## Risks
The generator mutates the shared `files` list by appending the generated manifest. Output naming depends on patch-number conventions, and missing patch numbers only yield warnings.

## Test/Build Signals
Good integration tests include manifest contents, default `/usr` prefix behavior, lowercase naming, and output extension formatting with and without explicit patch numbers.
