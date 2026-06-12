# Research: sources/cmake/Modules/FindXercesC.cmake

## Purpose
This module finds Apache Xerces-C++ headers and libraries, parses its version from the public headers, and publishes an imported target for downstream linking.

## Important APIs/Data Structures
- Result variables: `XercesC_FOUND`, `XercesC_VERSION`, `XercesC_INCLUDE_DIRS`, `XercesC_LIBRARIES`, `XercesC_LIBRARY`.
- Imported target: `XercesC::XercesC`.
- Helper function `_XercesC_GET_VERSION(version_hdr)`.
- Release/debug cache variables normalized through `SelectLibraryConfigurations.cmake`.

## Control Flow
The module first finds the include directory containing `xercesc/util/PlatformUtils.hpp`. If the matching version header exists, it parses major, minor, and revision macros, failing hard if any expected numeric macro is malformed. It then probes release and debug library names using version-sensitive candidates, collapses them via `select_library_configurations`, runs FPHSA with version handling, and creates `XercesC::XercesC` when successful.

## Dependencies
- `SelectLibraryConfigurations.cmake`.
- `FindPackageHandleStandardArgs`.
- Xerces version header format.

## Integration Points
Other find modules, notably `FindXalanC.cmake`, use this package as a prerequisite. Consumers can use either the imported target or the legacy include/library variables.

## Risks
The strict header parser will abort configuration if Xerces headers exist but contain an unexpected macro layout. This is correct for supported upstream layouts but brittle against vendor modifications. Library name heuristics also assume standard Xerces naming conventions.

## Test/Build Signals
Key signals are successful version-header parsing, discovery of usable release or debug libraries, and the FPHSA success path using `XercesC_VERSION` as the version source.
