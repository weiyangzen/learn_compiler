# Research: sources/cmake/Modules/CheckIPOSupported/main.cpp

## Purpose
Provides the executable entry point for the IPO capability probe, forcing the `CheckIPOSupported.cmake` test project to link a minimal multi-file program.

## Important APIs/Data Structures
Important API surface is the `main` function and its call into the helper symbol implemented by the sibling `foo.*` payload.

## Control Flow
The file enters through `main`, calls the helper function from another translation unit, and returns a trivial status so the probe focuses on build-system and linker behavior rather than runtime complexity.

## Dependencies
It depends on the matching `foo.c` or `foo.cpp` file being compiled into the same test target.

## Integration Points
This file is consumed only by the internal IPO test project assembled by `CheckIPOSupported.cmake`.

## Risks
Its small size means it validates flag acceptance and multi-unit linking, not semantic correctness of aggressive optimization in real programs.

## Test/Build Signals
The signal is whether the probe target links successfully with IPO enabled.
