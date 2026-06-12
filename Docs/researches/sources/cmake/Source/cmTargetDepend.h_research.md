# Research: sources/cmake/Source/cmTargetDepend.h

## Purpose
Defines a lightweight edge type for the global target dependency graph. It distinguishes link dependencies from utility dependencies while keeping ordering keyed only by the target pointer.

## Important APIs/Data Structures
`cmTargetDepend` wraps a `cmGeneratorTarget const*` plus mutable flags `Link`, `Util`, `Cross`, and a `cmListFileBacktrace`. `SetType`, `SetCross`, and `SetBacktrace` annotate the edge after insertion into a `std::set`. `cmTargetDependSet` is a typed alias over `std::set<cmTargetDepend>`.

## Control Flow
The main design choice is that ordering uses only the target pointer, while the edge metadata remains mutable so callers can upgrade an existing set entry from plain to link/util/cross without rebuilding the container.

## Dependencies
Depends on `cmGeneratorTarget` as the graph node type and `cmListFileCache.h` for backtrace capture.

## Integration Points
Used by dependency-graph code outside this file to store direct edges and later report whether a relation came from linking, utilities, or cross-directory behavior.

## Risks
Using mutable metadata inside an ordered set is safe only because ordering ignores the mutable fields. Any future change to comparison logic would invalidate that assumption. Pointer-based ordering also means object lifetime and stability matter.

## Test/Build Signals
There are no runtime checks here; correctness is inferred from graph algorithms compiling and preserving edge annotations. Backtrace storage suggests tests should verify diagnostics preserve the originating call site.
