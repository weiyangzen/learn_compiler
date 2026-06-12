# Research: sources/cmake/Tests/ExportImport/Export/testSharedLibRequired.h

## Purpose
Declares shared interfaces for `Export`, including `TESTSHAREDLIBREQUIRED_EXPORT`, so companion translation units can compile against a stable contract.

## Important APIs/Data Structures
- `struct TESTSHAREDLIBREQUIRED_EXPORT`
- include dependency `testsharedlibrequired_export.h`

## Control Flow
This header is declarative rather than procedural: consumers include it first, then companion sources provide the runtime behavior behind the declared symbols.

## Dependencies
- header `testsharedlibrequired_export.h`

## Integration Points
- Referenced by `sources/cmake/Tests/ExportImport/Export/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/ExportImport/Export/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/ExportImport/Export/testSharedLibDepends.h`
- Consumed from `sources/cmake/Tests/ExportImport/Export/testSharedLibRequired.cpp`
- Consumed from `sources/cmake/Tests/ExportImport/Export/testSharedLibRequiredUser.cpp`

## Risks
- Headers in these tests carry contract risk: even small signature changes can invalidate multiple compile probes at once.

## Test/Build Signals
- Header inclusion is part of the signal surface; missing include paths or incompatible declarations will fail early at compile time.
