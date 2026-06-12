# Research: sources/gcc/gcc/m2/mc/mcSearch.def

## Purpose
mcSearch.def mcSearch provides a mechanism to search selected directories. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `initSearchPath`, `prependSearchPath`, `findSourceFile`, `findSourceDefFile`, `findSourceModFile`, `setDefExtension`, `setModExtension`.

## Control Flow
The module models a search-path pipeline. Callers configure path state and extensions up front, then query for candidate source, definition, or implementation files during dependency resolution.

## Dependencies
Modula-2 imports tie it to `DynamicStrings: String`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/GmcSearch.h`.

## Integration Points
It connects command-line setup, preprocessing, or file discovery to the rest of the bootstrap compiler pipeline.

## Risks
File-path handling is sensitive to extensions and search-order rules, so small changes can alter which source or definition module is discovered.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
