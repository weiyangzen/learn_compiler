# Research: sources/cmake/Source/cmVSVersion.h

## Purpose
Declares small enums identifying known Visual Studio major versions and whether a solution targets an Express edition.

## Important APIs/Data Structures
Defines `cm::VS::Version` with explicit numeric encodings for VS14 through VS18, and `cm::VS::VersionExpress` with `No` and `Yes`.

## Control Flow
There is no runtime flow in this header. Its role is to provide a compact strongly typed vocabulary for other Visual Studio-related components.

## Dependencies
Only includes `<cstdint>`.

## Integration Points
Used by solution-writing and likely generator-selection code to choose the correct `.sln` banner text and other version-dependent behavior.

## Risks
The enum list is closed over known versions, so adding support for a newer Visual Studio release requires touching this file and any switches over it. The explicit numeric values matter because they encode major-version identity, not ordinal position.

## Test/Build Signals
The primary signal is exhaustive handling in downstream switches such as the `.sln` header writer. Compile failures or warnings on unhandled enum cases are useful maintenance cues here.
