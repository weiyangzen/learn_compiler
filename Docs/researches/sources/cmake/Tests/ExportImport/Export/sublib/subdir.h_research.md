# Research: sources/cmake/Tests/ExportImport/Export/sublib/subdir.h

## Purpose
Declares shared interfaces for `sublib`, including `SUBDIRLIB_EXPORT`, so companion translation units can compile against a stable contract.

## Important APIs/Data Structures
- `struct SUBDIRLIB_EXPORT`
- include dependency `subdirlib_export.h`

## Control Flow
This header is declarative rather than procedural: consumers include it first, then companion sources provide the runtime behavior behind the declared symbols.

## Dependencies
- header `subdirlib_export.h`

## Integration Points
- Consumed from `sources/cmake/Tests/ExportImport/Export/sublib/subdir.cpp`

## Risks
- Headers in these tests carry contract risk: even small signature changes can invalidate multiple compile probes at once.

## Test/Build Signals
- Header inclusion is part of the signal surface; missing include paths or incompatible declarations will fail early at compile time.
