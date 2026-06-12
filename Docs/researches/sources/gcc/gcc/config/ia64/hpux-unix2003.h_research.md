# Research: sources/gcc/gcc/config/ia64/hpux-unix2003.h

## Purpose
This tiny override switches the HP-UX IA-64 startup object from `unix98` to `unix2003` for HP-UX 11.31 and later, specifically to get the correct C99 `snprintf` behavior.

## Important APIs/Data Structures
- It undefines and replaces `STARTFILE_SPEC` with a version that selects `unix2003%O%s` from the HP-UX 32-bit or 64-bit library path.

## Control Flow
There is no runtime logic. GCC's driver later interprets the spec string and chooses the right startup object based on `-shared`, `-static`, and `-mlp64`.

## Dependencies
The file depends on the surrounding HP-UX IA-64 configuration already defining a base `STARTFILE_SPEC`, and on the presence of the `unix2003` startup objects in the expected system paths.

## Integration Points
It is an overlay header for a specific OS release level. The GCC driver and final link step are the direct consumers.

## Risks
Because the file only changes one string, the main risk is subtle but important: pointing at the wrong startup object changes libc startup semantics and can reintroduce incorrect standards-library behavior.

## Test/Build Signals
The practical signal is successful HP-UX linking against `unix2003.o` and correct `snprintf` semantics at runtime. The file itself has no compile-time complexity beyond spec-string correctness.
