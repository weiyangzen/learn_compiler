# Research: sources/cmake/Source/cmXcFramework.h

## Purpose
Declares data structures and APIs for parsing `.xcframework` metadata and selecting a suitable contained library.

## Important APIs/Data Structures
- Platform enums: `cmXcFrameworkPlistSupportedPlatform` and `cmXcFrameworkPlistSupportedPlatformVariant`.
- `cmXcFrameworkPlistLibrary` stores identifier, library/header paths, supported architectures, platform, and optional variant.
- `cmXcFrameworkPlist` stores the plist path, the list of available libraries, and `SelectSuitableLibrary`.
- Free function `cmParseXcFrameworkPlist` parses a normalized `.xcframework` path.

## Control Flow
The API shape separates parsing from selection: first obtain a parsed plist model, then ask it to choose a library using makefile and backtrace context.

## Dependencies
- `cm::optional`.
- `cmListFileCache.h` for backtrace support.
- Forward declaration of `cmMakefile`.

## Integration Points
This header is the public contract for Apple-specific code that consumes `.xcframework` bundles and needs structured metadata instead of raw plist parsing.

## Risks
The parsed model stores relative paths and metadata but does not itself enforce architecture compatibility; consumers may assume more selection logic than is actually present.

## Test/Build Signals
Behavioral validation is centered on parsed field mapping and library selection outcomes under different Apple platform contexts.
