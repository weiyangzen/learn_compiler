# Research: sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/StyleA_Custom.json

## Purpose

`StyleA_Custom.json` is a static fixture consumed by the `QtAutogen/RerunMocPlugin` tests. Its value lies in the exact content and path identity rather than executable behavior.

## Important APIs and Data Structures

The file is pure fixture data rather than executable logic. Its important payload is the recorded content `{ "Keys": [ "Rocket", "Starbuster" ] }`.

## Control Flow

The file has no intrinsic control flow. Its contents are consumed by the neighboring test or generated-code path as static input, so ordering only matters to the parser or byte-for-byte comparison performed elsewhere.

## Dependencies

The file is staged or compared through the build logic in `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/CMakeLists.txt`. Its strongest dependency is exact textual stability because the tests compare literal content rather than normalized semantics.

## Integration Points

The file integrates into the `QtAutogen/RerunMocPlugin` test lane under `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin`. It is wired into configuration by `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/CMakeLists.txt`. It relies on companion fixtures in the same directory, notably `CMakeLists.txt`, `StyleA.cpp`, `StyleA.hpp`, `StyleA.json`, `StyleB.cpp`, `StyleB.hpp`.

## Risks

The risk is fixture drift: if the consuming code changes its schema or lookup rules, this static data can become stale while still looking superficially correct.

## Test/Build Signals

The file is built or staged through `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/CMakeLists.txt`. Success comes from the surrounding test continuing to consume the file without schema or path mismatches.
