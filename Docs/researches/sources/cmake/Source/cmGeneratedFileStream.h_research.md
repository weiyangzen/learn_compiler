# Research: sources/cmake/Source/cmGeneratedFileStream.h

## Purpose
Declares the stream wrapper CMake uses to write generated files atomically via temporary files and optional post-processing.

## Important APIs/Data Structures
- `cmGeneratedFileStreamBase` owns destination/temp-file lifecycle and replacement policy.
- `cmGeneratedFileStream` inherits privately from the base and publicly from `cmsys::ofstream`.
- Public features include:
  - staged open/close,
  - copy-if-different,
  - compression,
  - custom destination/temp naming,
  - alternate encoding writes,
  - `GetTempName()` for callers that need the staging path.

## Control Flow
- The design intentionally splits lifecycle management from the actual ofstream so the temp-file base is constructed first and destructed last.
- The destructor comment documents the critical invariant: stream state is sampled before the underlying stream closes, then the base decides whether replacement is safe.

## Dependencies
- Uses `cmsys/FStream.hxx` and `cm_codecvt_Encoding.hxx`.
- Depends on standard strings and the implementation's system-tools helpers.

## Integration Points
- Provides a reusable output primitive for many generators and code paths that emit files.
- Supports both constructor-open and delayed-open use cases.

## Risks
- Private inheritance means callers only see the public stream API exposed by this wrapper; accidental slicing or misuse is unlikely, but lifecycle expectations are strict.
- Any future feature that bypasses temp-file staging would undermine the class's core guarantee.

## Test/Build Signals
- Interface tests should confirm open/close semantics, access to `GetTempName`, and encoding/compression toggles.
- Implementation tests carry the main behavioral burden.
