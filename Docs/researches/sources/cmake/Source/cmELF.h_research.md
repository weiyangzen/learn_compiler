# Research: sources/cmake/Source/cmELF.h

## Purpose
Declares the public ELF inspection interface used by CMake code that needs basic binary metadata from ELF files.

## Important APIs/Data Structures
- Construction from an input filename and boolean conversion via `operator bool`.
- File metadata accessors: `GetFileType`, `GetMachine`, `GetNumberOfSections`, `HasDynamicSection`, `IsMIPS`, `PrintInfo`, `GetErrorMessage`.
- Dynamic-section helpers: `GetDynamicEntryPosition`, `GetDynamicEntries`, `EncodeDynamicEntries`, `GetSOName`, `GetRPath`, `GetRunPath`.
- Public nested types: `FileType`, `StringEntry`, and `DynamicEntryList`.
- Static tag constants `TagRPath`, `TagRunPath`, `TagMipsRldMapRel`.

## Control Flow
The interface is lazy-friendly: construction validates the file enough to create an internal parser, while deeper information such as dynamic strings is obtained on demand.

## Dependencies
Uses standard integer/container types and forward declares `cmELFInternal`.

## Integration Points
This header provides a small, self-contained alternative to shelling out to ELF inspection tools for buildsystem tasks like RPATH analysis or patching.

## Risks
Many methods return sentinel values on invalid state instead of throwing, so callers need to check validity explicitly. `StringEntry` exposes file offsets and sizes, which are powerful but easy to misuse if callers assume rewritten binaries are still in sync.

## Test/Build Signals
The type's observable contract is narrow and testable: validity checks, returned file types, dynamic-entry access, and error-message population.
