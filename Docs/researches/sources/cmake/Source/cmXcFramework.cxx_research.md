# Research: sources/cmake/Source/cmXcFramework.cxx

## Purpose
Implements parsing and validation of `.xcframework` `Info.plist` metadata and selection of the library variant that matches the active Apple platform context.

## Important APIs/Data Structures
- `cmParseXcFrameworkPlist` parses, validates, caches, and returns `cmXcFrameworkPlist`.
- JSON-helper builders map plist/JSON fields into `PlistMetadata`, `cmXcFrameworkPlist`, and `cmXcFrameworkPlistLibrary`.
- `cmXcFrameworkPlist::SelectSuitableLibrary` chooses one library entry based on `CMAKE_SYSTEM_NAME` and Apple simulator/catalyst state.

## Control Flow
Parsing first checks the global-generator cache, then loads `Info.plist` through `cmParsePlist`, validates the package type and format version, populates the plist model through helper binders, stores the result in the cache, and returns it. Selection then derives the requested platform variant from the `cmMakefile`, maps each supported platform enum to a CMake system name string, and returns the first exact match on system name and variant.

## Dependencies
- `cmPlistParser`, `cmJSONHelpers`, and `cmJSONState` for plist parsing and structured extraction.
- `cmGlobalGenerator` for caching parsed plist contents.
- `cmMakefile`, `cmMessageType`, and `cmake.h` for context and fatal-error reporting.

## Integration Points
This logic supports Apple-platform framework consumption in generator or target-linking code that needs to pick the correct library inside an `.xcframework`.

## Risks
Selection currently matches only system name and simulator/catalyst variant, not architectures, even though architectures are parsed and stored. Validation is strict about `CFBundlePackageType == "XFWK"` and format version `"1.0"`, so future plist formats will require explicit updates.

## Test/Build Signals
Tests should cover plist validation failures, cache hits, platform and variant matching for macOS/iOS/tvOS/watchOS/visionOS, and the no-match fatal error path. Build coverage depends on plist and JSON helper infrastructure.
