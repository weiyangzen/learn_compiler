# Research: sources/cmake/Tests/CxxOnly/libcxx1.h

## Purpose
Declares shared interfaces for `CxxOnly`, including `LibCxx1Class`, so companion translation units can compile against a stable contract.

## Important APIs/Data Structures
- `class LibCxx1Class`

## Control Flow
This header is declarative rather than procedural: consumers include it first, then companion sources provide the runtime behavior behind the declared symbols.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Consumed from `sources/cmake/Tests/CxxOnly/cxxonly.cxx`
- Consumed from `sources/cmake/Tests/CxxOnly/libcxx1.cxx`

## Risks
- The artifact is intentionally tiny, which is good for isolation but means failures often reflect surrounding CMake wiring rather than the file itself.

## Test/Build Signals
- Acts as auxiliary input, so the signal is whether CMake propagates or installs the file at the right path.
