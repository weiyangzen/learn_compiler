# Research: sources/cmake/Tests/Framework/fooBoth.h

## Purpose
This file declares headers/macros that shape compilation behavior in the surrounding build test; is compiled or consumed by targets such as foo, fooStatic.

## Important APIs/Data Structures
- The file is intentionally small; its important interface is the exported/compiled symbol surface consumed by the surrounding test harness.

## Control Flow
- The file contributes compile-time control flow by changing declarations, includes, or macro state for translation units that include it.

## Dependencies
- Nearby companion files in the same test fixture include: CMakeLists.txt, bar.cxx, foo.cxx, foo.h, foo2.h, fooDeepPublic.h, fooNeither.h, fooPrivate.h.
- Build integration is described by `sources/cmake/Tests/Framework/CMakeLists.txt`.

## Integration Points
- The file is wired into CMake targets: foo, fooStatic.

## Risks
- Header-only fixtures can create subtle platform/compiler differences because include order and macro propagation matter.

## Test/Build Signals
- Compilation signal comes from targets foo, fooStatic.
