# Research: sources/gcc/gcc/m2/mc-boot/GStrCase.h

## Purpose
`GStrCase.h` defines the exported case-conversion ABI for the runtime string helpers.

## Important APIs/Data Structures
The header declares uppercase/lowercase conversion for full strings and single characters: `StrToUpperCase`, `StrToLowerCase`, `Cap`, and `Lower`.

## Control Flow
No implementation logic is present. The API divides whole-string conversion from primitive character conversion, which lets callers avoid extra buffers when only one character matters.

## Dependencies
This header only uses the generated runtime preamble.

## Integration Points
Any generated code that needs predictable ASCII case conversion can include this interface, and the string routines complement `GStrLib`.

## Risks
The declarations do not advertise the ASCII-only limitation or truncation behavior, so callers need implementation knowledge for non-English text and exact buffer sizing.

## Test/Build Signals
The file is a straightforward declaration header. Link compatibility with `GStrCase.cc` is the primary build concern.
