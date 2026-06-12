# Research: sources/cmake/Tests/PerConfig/pcStatic.c

## Purpose
Provides a source unit used by the `PerConfig` test to trigger a specific compile, link, or runtime condition.

## Important APIs/Data Structures
- Notable compile-time symbols referenced: `INFO`

## Control Flow
- The file has little standalone runtime flow; its behavior is mostly observed through successful compilation, linkage, or symbol export.

## Dependencies
- Has no heavy source-level dependencies beyond the standard runtime or the build flags injected by the surrounding CMake test.

## Integration Points
- Integrated via a nearby `CMakeLists.txt` target declaration; the surrounding test decides whether this file is compiled, linked, executed, or merely scanned by generator logic.

## Risks
- Because these are mostly harness inputs, regressions often appear as build-system mismatches rather than defects visible from reading the source alone.

## Test/Build Signals
- Compilation/link success under the flags chosen by the surrounding CMake test is the primary build signal.
