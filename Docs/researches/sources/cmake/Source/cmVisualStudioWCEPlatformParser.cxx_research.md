# Research: sources/cmake/Source/cmVisualStudioWCEPlatformParser.cxx

## Purpose
Implements XML parsing of `WCE.VCPlatform.config` to discover Windows CE SDK metadata for Visual Studio generators. It can either enumerate available platform names or locate one required platform and expose its directories, macros, and OS version.

## Important APIs/Data Structures
- `ParseVersion` locates the Visual Studio and VC install directories from the registry and parses the platform config file.
- `StartElement`, `EndElement`, and `CharacterDataHandler` override `cmXMLParser` hooks.
- `Macros`, `Include`, `Library`, `Path`, `PlatformName`, `OSMajorVersion`, and `OSMinorVersion` store extracted SDK state.
- `FixPaths` expands Visual Studio macros and normalizes path separators.

## Control Flow
`ParseVersion` queries registry keys derived from `cmGlobalVisualStudioGenerator::GetRegistryBase`, normalizes the returned paths, and parses `vcpackages/WCE.VCPlatform.config`. During XML parsing, `StartElement` clears per-platform state, captures `<Macro>` and `<Directories>` attributes, and `EndElement` records text content into the current platform fields.

If no required platform name was supplied, the parser collects `PlatformName` values into `AvailablePlatforms`. If a required name is supplied, `EndElement("Platform")` marks the parser as found when the parsed platform name matches, and subsequent callbacks short-circuit.

## Dependencies
- `cmXMLParser` for Expat-backed SAX parsing.
- `cmGlobalVisualStudioGenerator` for the registry-base path.
- `cmSystemTools` for registry reads, string replacement, and slash normalization.
- `cmStringAlgorithms` for `cmStrCat`.

## Integration Points
Visual Studio generator code can use this class both for platform discovery and for extracting include/library/path settings for a specific Windows CE SDK. The returned directory strings still reflect the config-file semantics, including `%PATH%` substitution and Visual Studio installation macros.

## Risks
Registry lookup failure causes `ParseVersion` to fail immediately, so the parser is tightly coupled to legacy Visual Studio registry layout. `FixPaths` performs multiple slash conversions and string substitutions in place, which is simple but sensitive to unexpected macro patterns. The match against `RequiredName` is exact and case-sensitive.

## Test/Build Signals
Relevant tests would cover registry-key construction, enumeration mode versus required-name mode, path macro expansion, and early-stop behavior after a platform match. Build-wise, the file depends on XML parsing support and Visual Studio generator registry helpers being available.
