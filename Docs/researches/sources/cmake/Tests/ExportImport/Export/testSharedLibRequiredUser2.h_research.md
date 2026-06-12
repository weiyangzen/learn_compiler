# Research: sources/cmake/Tests/ExportImport/Export/testSharedLibRequiredUser2.h

## Purpose
Declares shared interfaces for `Export`, including `TESTSHAREDLIBREQUIREDUSER2_EXPORT`, so companion translation units can compile against a stable contract.

## Important APIs/Data Structures
- `struct TESTSHAREDLIBREQUIREDUSER2_EXPORT`
- include dependency `testSharedLibRequired.h`
- include dependency `testsharedlibrequireduser2_export.h`

## Control Flow
This header is declarative rather than procedural: consumers include it first, then companion sources provide the runtime behavior behind the declared symbols.

## Dependencies
- header `testSharedLibRequired.h`
- header `testsharedlibrequireduser2_export.h`
- sibling artifact `testSharedLibRequired.h`

## Integration Points
- Referenced by `sources/cmake/Tests/ExportImport/Export/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/try_compile/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/ExportImport/Export/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/ExportImport/Export/testSharedLibRequiredUser2.cpp`
- Touches sibling `sources/cmake/Tests/ExportImport/Export/testSharedLibRequired.h`

## Risks
- Headers in these tests carry contract risk: even small signature changes can invalidate multiple compile probes at once.

## Test/Build Signals
- Header inclusion is part of the signal surface; missing include paths or incompatible declarations will fail early at compile time.
