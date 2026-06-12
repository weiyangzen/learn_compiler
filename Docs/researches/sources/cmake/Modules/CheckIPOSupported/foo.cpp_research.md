# Research: sources/cmake/Modules/CheckIPOSupported/foo.cpp

## Purpose
Provides one translation unit of the IPO test payload so the surrounding `CheckIPOSupported.cmake` probe can verify cross-unit optimization rather than a degenerate single-file build.

## Important APIs/Data Structures
Important symbols are the tiny helper function(s) defined in this file and intentionally kept separate from `main.*` so LTO/IPO has multiple units to consume.

## Control Flow
There is no runtime control flow beyond the helper function body. The surrounding IPO probe simply compiles this file as part of a multi-file test target.

## Dependencies
The file is only meaningful when compiled together with its sibling `main.c` or `main.cpp` under the `CheckIPOSupported.cmake` test harness.

## Integration Points
Its sole integration point is the IPO capability probe. It is not part of the user-facing build graph.

## Risks
Because the payload is deliberately tiny, it proves the plumbing for IPO flags and archive/link steps more than it proves performance or complex optimizer behavior.

## Test/Build Signals
A successful IPO probe compile/link that includes this file is the only relevant signal.
