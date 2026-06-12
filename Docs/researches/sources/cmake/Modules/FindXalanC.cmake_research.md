# Research: sources/cmake/Modules/FindXalanC.cmake

## Purpose
This module finds Apache Xalan-C++ and exposes it as a conventional CMake package, including version parsing and an imported target. It also enforces Xalan’s dependency on Xerces-C++.

## Important APIs/Data Structures
- Result variables: `XalanC_FOUND`, `XalanC_VERSION`, `XalanC_INCLUDE_DIRS`, `XalanC_LIBRARIES`, `XalanC_LIBRARY`.
- Imported target: `XalanC::XalanC`.
- Helper function `_XalanC_GET_VERSION(version_hdr)`.
- Dependency on `find_package(XercesC ...)`.

## Control Flow
The module finds the Xalan include root, parses `xalanc/Include/XalanVersion.hpp` to compute major/minor/patch values, then searches for release and debug Xalan libraries using version-aware name candidates. `SelectLibraryConfigurations.cmake` normalizes those variants into `XalanC_LIBRARY`. It then finds XercesC, propagating `REQUIRED` when appropriate, and runs FPHSA over Xalan headers, libraries, version, and `XercesC_FOUND`. On success it assembles combined include/library lists and creates `XalanC::XalanC` with a transitive link to `XercesC::XercesC`.

## Dependencies
- `SelectLibraryConfigurations.cmake`.
- `FindPackageHandleStandardArgs`.
- `FindXercesC.cmake`.
- Xalan version header layout.

## Integration Points
Consumers typically link `XalanC::XalanC` and thereby inherit Xerces transitively. The module also supports legacy variable-based consumption by exposing merged include and library lists.

## Risks
Version parsing is strict and intentionally fatal if header macros do not match expectations. Discovery quality depends on header availability before library naming can benefit from parsed version numbers. Any Xerces failure invalidates the whole package.

## Test/Build Signals
Signals include successful header parsing, resolution of at least one library configuration, `XercesC_FOUND`, and the final FPHSA pass with `VERSION_VAR XalanC_VERSION`.
