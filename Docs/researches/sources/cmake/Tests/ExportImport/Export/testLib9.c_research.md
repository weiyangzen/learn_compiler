# Research: sources/cmake/Tests/ExportImport/Export/testLib9.c

## Purpose
Implements helper symbols such as `testLib9` for the `Export` test scenario.

## Important APIs/Data Structures
- function `testLib9()`
- string literal `testLib9ObjPub_USED not defined!`
- string literal `testLib9ObjPriv_USED not defined!`
- string literal `testLib9ObjIface_USED defined but should not be!`

## Control Flow
the file contributes callable helpers `testLib9()`.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Referenced by `sources/cmake/Tests/ExportImport/Export/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/ExportImport/Export/CMakeLists.txt`

## Risks
- Most runtime logic is minimal; the main risk is that the file encodes a very specific link/compile assumption for the surrounding CMake regression test.

## Test/Build Signals
- Provides symbols that other test targets must resolve at link time.
