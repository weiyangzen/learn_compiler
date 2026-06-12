# Research: sources/cmake/Tests/ExportImport/Export/Interface/headeronly/headeronly.h

## Purpose
Declares shared interfaces for `headeronly`, including `HeaderOnly`, so companion translation units can compile against a stable contract.

## Important APIs/Data Structures
- `struct HeaderOnly`

## Control Flow
This header is declarative rather than procedural: consumers include it first, then companion sources provide the runtime behavior behind the declared symbols.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Referenced by `sources/cmake/Tests/ExportImport/Export/Interface/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/Interface/CMakeLists.txt`
- Consumed from `sources/cmake/Tests/ExportImport/Export/Interface/CMakeLists.txt`

## Risks
- Headers in these tests carry contract risk: even small signature changes can invalidate multiple compile probes at once.

## Test/Build Signals
- Acts as auxiliary input, so the signal is whether CMake propagates or installs the file at the right path.
