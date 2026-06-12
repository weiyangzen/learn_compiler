# Research: sources/cmake/Tests/CxxOnly/libcxx2.h

## Purpose
Declares shared interfaces for `CxxOnly`, including `CM_TEST_LIB_EXPORT`, so companion translation units can compile against a stable contract.

## Important APIs/Data Structures
- `class CM_TEST_LIB_EXPORT`

## Control Flow
This header is declarative rather than procedural: consumers include it first, then companion sources provide the runtime behavior behind the declared symbols.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Consumed from `sources/cmake/Tests/CxxOnly/cxxonly.cxx`
- Consumed from `sources/cmake/Tests/CxxOnly/libcxx2.cxx`

## Risks
- Headers in these tests carry contract risk: even small signature changes can invalidate multiple compile probes at once.

## Test/Build Signals
- Acts as auxiliary input, so the signal is whether CMake propagates or installs the file at the right path.
