# Research: sources/cmake/Source/cmVisualStudioWCEPlatformParser.h

## Purpose
Declares an XML parser specialized for Visual Studio Windows CE platform configuration files. The interface exposes SDK discovery results such as architecture family, include/library/path directories, OS version, and available platform names.

## Important APIs/Data Structures
- `ParseVersion(char const* version)` is the high-level entry point that locates and parses the config file for a Visual Studio version.
- Query accessors include `Found`, `GetArchitectureFamily`, `GetOSVersion`, `GetIncludeDirectories`, `GetLibraryDirectories`, `GetPathDirectories`, and `GetAvailablePlatforms`.
- Internal state is stored in strings for directories and versions, a `std::map<std::string, std::string>` for macros, and a vector of available platform names.

## Control Flow
The header shows a SAX-style design inherited from `cmXMLParser`: `StartElement`, `EndElement`, and `CharacterDataHandler` are the hooks that drive state population. Parsed directory getters funnel through a private `FixPaths` helper, so returned values are postprocessed rather than raw XML text.

## Dependencies
- Inherits from `cmXMLParser`.
- Uses standard containers for macros and platform lists.
- Carries install-directory strings used for later macro replacement.

## Integration Points
This class is a narrow bridge between Visual Studio version probing and Windows CE SDK-specific environment extraction. The optional constructor parameter `name` selects between enumeration and focused lookup modes.

## Risks
The API surface implies mutable internal state across parses, so callers should not assume thread safety or reuse across unrelated probes without resetting expectations. The `GetArchitectureFamily` return type is a raw `char const*`, which is only valid while the underlying map entry remains alive.

## Test/Build Signals
Header consumers rely on the implementation to respect the `cmXMLParser` contract and populate all getters after `ParseVersion`. API tests should verify both `Found()` behavior and the formatting of returned directory strings.
