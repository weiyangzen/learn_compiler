# Research: sources/cmake/Source/CPack/WiX/cmWIXSourceWriter.h

## Purpose
Declares the reusable base writer for WiX XML and include files.

## Important APIs/Data Structures
- `GuidType` selects WiX-generated versus CMake-generated GUIDs.
- `RootElementType` selects `Wix` versus `Include` roots.
- Public API exposes element writing, attributes, text nodes, processing instructions, GUID helpers, and attribute escaping.
- Internal state includes an output stream, open-element stack, source filename, and component GUID policy.

## Control Flow
The header makes the writer intentionally incremental and stack-based. Derived writers build specialized XML documents by sequencing the generic writer methods.

## Dependencies
Depends on `cmsys::ofstream`, `cmCPackLog`, and basic STL containers.

## Integration Points
Base class for all WiX XML emitters; also instantiated directly by `cmCPackWIXGenerator` to write `.wxi` include fragments.

## Risks
The API assumes callers preserve element discipline manually. Misordered calls or forgotten closes become runtime logging issues rather than compile-time errors.

## Test/Build Signals
This header is central to the WiX source-emission subsystem. Any interface change forces synchronized updates in all specialized writers.
