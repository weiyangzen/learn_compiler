# Research: sources/cmake/Source/cmLinkLineComputer.h

## Purpose
Declares the base helper that converts `cmComputeLinkInformation` into linker command-line fragments.

## Important APIs/Data Structures
- Public APIs compute link path, framework path, RPATH, direct libraries, and final library strings.
- Virtual methods `ConvertToLinkReference`, `ComputeLinkLibraries`, and `GetLinkerLanguage` allow specialization.
- Stored state includes `StateDir`, `OutputConverter`, and formatting flags for response files, Watcom quoting, ninja-multi mode, and relink mode.

## Control Flow
The class is configurable before use and then invoked to emit different command-line segments. Subclasses can override only the parts that differ, such as device linking.

## Dependencies
Depends on `cmStateDirectory.h`, `cmValue.h`, and forward-declares `cmComputeLinkInformation`, `cmGeneratorTarget`, `cmOutputConverter`, and `BT`.

## Integration Points
It is a central abstraction in link-line generation and is subclassed by `cmLinkLineDeviceComputer`.

## Risks
Because behavior is split between base and overrides, callers must choose the right implementation for the link mode they are generating.

## Test/Build Signals
The API suggests tests around formatting flags, override dispatch, and each emitted link-fragment category.
