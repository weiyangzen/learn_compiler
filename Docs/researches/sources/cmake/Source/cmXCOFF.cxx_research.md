# Research: sources/cmake/Source/cmXCOFF.cxx

## Purpose
Implements parsing and optional in-place rewriting of XCOFF binaries on AIX, specifically to inspect and modify the loader import file table entry that stores `LIBPATH`/RPATH information.

## Important APIs/Data Structures
- `cmXCOFF` constructs a parser around a file and exposes `GetLibPath`, `SetLibPath`, and `RemoveLibPath`.
- `cmXCOFFInternal` is the abstract implementation base owning the stream and error-message bridge.
- `Impl<XCOFF32>` and `Impl<XCOFF64>` specialize parsing for 32-bit and 64-bit XCOFF layouts.
- `FileHeader`, `AuxHeader`, `LoaderSectionHeader`, `LoaderHeader`, and `LoaderImportFileTable` are the central parsed structures.

## Control Flow
Construction opens the file, optionally handles AIX big-archive wrappers, reads the magic number, and selects either the 32-bit or 64-bit implementation. The chosen `Impl` reads the file header, auxiliary header, loader section header, loader header, and then the loader import file table where `LIBPATH` resides as a leading NUL-terminated string.

`GetLibPath` returns the first string in that table. `SetLibPath` normalizes the requested path to include `/usr/lib` and `/lib`, verifies the replacement fits in the existing table size, rewrites the table buffer, updates the loader-header table-length field, and writes the changes back to disk. `RemoveLibPath` delegates to `SetLibPath({})`.

## Dependencies
- AIX system headers `xcoff.h` and `ar.h`, enabled only when `CMake_USE_XCOFF_PARSER` and `_AIX` are active.
- `cmsys/FStream.hxx` for binary I/O.
- `cmStringAlgorithms.h` for prefix/suffix checks while normalizing `LIBPATH`.

## Integration Points
This parser is used where CMake needs to inspect or patch RPATH-like metadata in AIX binaries and archives. The public `cmXCOFF` wrapper keeps the file-format specifics out of higher-level installation or relinking code.

## Risks
The implementation assumes native endianness and explicitly notes that byte swapping is unimplemented. `SetLibPath` cannot grow the loader import file table, so longer replacement paths fail. Big-archive handling is delicate because offsets depend on archive-header parsing and alignment rules.

## Test/Build Signals
Build coverage is AIX-only and gated by `CMake_USE_XCOFF_PARSER`. Tests should exercise XCOFF32 and XCOFF64 inputs, standalone binaries and `.a` archives, invalid loader-section layouts, read-only mode versus read-write mode, and `LIBPATH` replacement size limits.
