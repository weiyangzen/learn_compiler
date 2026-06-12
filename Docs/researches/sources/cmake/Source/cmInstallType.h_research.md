# Research: sources/cmake/Source/cmInstallType.h

## Purpose
Defines the install artifact categories understood by the `file(INSTALL)` emission layer.

## Important APIs/Data Structures
- `enum cmInstallType` enumerates `EXECUTABLE`, `STATIC_LIBRARY`, `SHARED_LIBRARY`, `MODULE_LIBRARY`, `FILES`, `PROGRAMS`, and `DIRECTORY`.

## Control Flow
This header contains no executable logic. Control flow is indirect: generator code selects one of these enum values and passes it to lower-level install rule emission.

## Dependencies
The file is intentionally standalone and has no include dependencies.

## Integration Points
It is shared vocabulary across install generators such as target, runtime dependency, and file/script install emitters.

## Risks
Because this is a plain enum, adding or reordering values can affect switch statements and serialized assumptions elsewhere.

## Test/Build Signals
Build signals are all downstream: tests should verify each generator chooses the expected enum for its artifact type.
