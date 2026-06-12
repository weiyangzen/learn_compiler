# Research: sources/cmake/Tests/ExportImport/Export/testLib9ObjIface.c

## Purpose
Implements helper symbols such as `testLib9ObjPub`, `testLib9ObjPriv` for the `Export` test scenario.

## Important APIs/Data Structures
- function `testLib9ObjPub()`
- function `testLib9ObjPriv()`

## Control Flow
the file contributes callable helpers `testLib9ObjPub()`, `testLib9ObjPriv()`.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Referenced by `sources/cmake/Tests/ExportImport/Export/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/ExportImport/Export/CMakeLists.txt`

## Risks
- Most runtime logic is minimal; the main risk is that the file encodes a very specific link/compile assumption for the surrounding CMake regression test.

## Test/Build Signals
- Provides symbols that other test targets must resolve at link time.
