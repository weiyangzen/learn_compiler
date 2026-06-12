# Research: sources/cmake/Tests/ExportImport/Export/systemlib.h

## Purpose
Declares shared interfaces for `Export`, including `systemlib_EXPORT`, so companion translation units can compile against a stable contract.

## Important APIs/Data Structures
- `struct systemlib_EXPORT`

## Control Flow
This header is declarative rather than procedural: consumers include it first, then companion sources provide the runtime behavior behind the declared symbols.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Referenced by `sources/cmake/Tests/ExportImport/Export/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/ExportImport/Export/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/ExportImport/Export/systemlib.cpp`

## Risks
- Headers in these tests carry contract risk: even small signature changes can invalidate multiple compile probes at once.

## Test/Build Signals
- Provides symbols that other test targets must resolve at link time.
