# Research: sources/cmake/Source/cmCMakePath.cxx

## Purpose
Implements path-normalization and formatting helpers for `cmCMakePath`, bridging generic string paths, wide/narrow extensions, absolute resolution, prefix checks, and native-path emission.

## Important APIs/Data Structures
- Exposes or references `cmCMakePath::ReplaceWideExtension`.
- Exposes or references `cmCMakePath::GetWideExtension`.
- Exposes or references `cmCMakePath::GetNarrowStem`.
- Exposes or references `cmCMakePath::Absolute`.
- Exposes or references `cmCMakePath::IsPrefix`.
- Exposes or references `cmCMakePath::FormatPath`.

## Control Flow
The methods operate on an underlying `cm::filesystem::path` representation. They derive alternate extensions or stems, resolve a path against a base directory, compare prefix relationships, reformat path separators based on requested output format, and materialize native string or wide-string paths for platform-specific consumers.

## Dependencies
- Includes `cmConfigure.h`.
- Includes `cmCMakePath.h`.
- Includes `string`.
- Includes `cmStringAlgorithms.h`.
- Includes `cm/filesystem`.
- Includes `cm/string_view`.

## Integration Points
Integrated with the surrounding CMake source layer through direct inclusion and calls from other Source translation units. The file primarily exchanges state through objects declared in the same Source subtree.

## Risks
Path APIs are notoriously platform-sensitive. Small normalization or formatting changes can affect cache keys, generated command lines, or dependency deduplication, especially on Windows where wide/native conversions matter.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmCMakePath.cxx` with about 153 source lines. Contains Windows-specific compilation branches. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
