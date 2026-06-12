# Research: sources/cmake/Source/cmTargetTraceDependencies.h

## Purpose
Declares the helper class that traces source and custom-command dependencies for a generator target.

## Important APIs/Data Structures
Public API is the constructor taking `cmGeneratorTarget*` and the `Trace()` method. Private state includes queue/set tracking for sources, a memoizing `NameMap`, and helper methods `QueueSource`, `FollowName`, `FollowNames`, `IsUtility`, and custom-command scanners.

## Control Flow
The header shows a work-queue design: seed state in the constructor, then perform a breadth-first trace through files and generated outputs.

## Dependencies
Depends on `cmGeneratorTarget`, `cmLocalGenerator`, STL queue/map/set/vector types, and forward declarations for makefile/source/custom-command classes.

## Integration Points
Used by generator-side target preparation code before writing dependency edges or compile rules.

## Risks
The interface is compact, but the stored mutable tracing state means instances are single-use and order-sensitive.

## Test/Build Signals
Compile-time compatibility with generator-target structures is the main signal. Runtime tests should verify traced-source accumulation and utility detection.
