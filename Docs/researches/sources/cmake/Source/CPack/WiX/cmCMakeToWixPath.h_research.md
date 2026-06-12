# Research: sources/cmake/Source/CPack/WiX/cmCMakeToWixPath.h

## Purpose
Declares the small WiX path-conversion helper used throughout the WiX packaging pipeline.

## Important APIs/Data Structures
- Declares `CMakeToWixPath(std::string const&)`.
- No state or classes; this is a pure utility declaration.

## Control Flow
All control flow lives in the implementation. The header exists to decouple WiX generator/writer code from the platform-specific conversion logic.

## Dependencies
Only depends on `<string>` and build configuration headers.

## Integration Points
Imported by WiX source writers and the main WiX generator when paths are embedded into XML or tool invocations.

## Risks
Because the API is so small, semantic drift between platforms is easy to miss; callers assume the returned path is valid for WiX without further checks.

## Test/Build Signals
Compilation impact is low, but any signature change would affect most WiX packaging translation units.
