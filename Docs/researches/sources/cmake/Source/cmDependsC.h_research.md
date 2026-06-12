# Research: sources/cmake/Source/cmDependsC.h

## Purpose
Declares the C/C++ dependency scanner implementation that extends `cmDepends` with include-graph traversal and cache management.

## Important APIs/Data Structures
- Constructors for default and scanning instances.
- Override `WriteDependencies`.
- `Scan` scans one file stream for include directives.
- Regex members define line matching, recursive-scan filtering, complaint filtering, and transform behavior.
- `UnscannedEntry` and `cmIncludeLines` represent queued includes and cached per-file scan results.

## Control Flow
The header encodes a queue-driven graph walk: sources seed `Unscanned`, `Scan` extracts new include entries, and `FileCache`/`HeaderLocationCache` avoid repeated work across runs.

## Dependencies
Depends on `cmsys::RegularExpression`, STL maps/queues/sets, and the `cmDepends` base class.

## Integration Points
Used by Makefile generator dependency passes for C and C++. The cache filename and regex settings are derived from the selected language and build directory.

## Risks
State is stored across the lifetime of the scanner, so callers should not share one instance across unrelated targets. The public nested structs are simple but central to cache serialization semantics.

## Test/Build Signals
The header shows clear extension points around scanning and transform setup. Runtime validation should cover queue population, regex configuration, and cache persistence.
