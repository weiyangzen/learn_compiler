# Research: sources/cmake/Source/CTest/cmCTestDiscoverTests.h

## Purpose
Provides the narrow declaration for the dynamic test discovery helper function.

## Important APIs/Data Structures
The interface is a single free function, `cmCTestDiscoverTests(cmTestDiscoveryArgs const&, cmCTestTestHandler*, cmExecutionStatus&)`. The header only forward-declares the argument struct, handler type, and execution status type.

## Control Flow
The declaration shows this code is intended as a helper invoked from another command path rather than a standalone class. The `bool` return plus `cmExecutionStatus` parameter signal a success/error contract consistent with other CMake command helpers.

## Dependencies
Only `cmConfigure.h` is included directly; everything else is forward declared to minimize compile surface.

## Integration Points
Callers supply fully parsed discovery arguments and a live `cmCTestTestHandler`, making this function an integration seam between argument parsing and test registration.

## Risks
Because the header is so thin, most semantic guarantees live only in the implementation and in the shape of `cmTestDiscoveryArgs`. Incorrect caller assumptions about ownership or property formatting will not be prevented here.

## Test/Build Signals
Build impact is limited to signature compatibility. Any behavior validation must come from callers that exercise discovery end to end.
