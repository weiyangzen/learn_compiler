# Research: sources/gcc/gcc/m2/gm2version.h

## Purpose
Declares the gm2 frontend version-reporting entry point.

## Important APIs/Data Structures
The entire interface is `extern void gm2_version (int need_to_exit);`. There are no data structures or supporting macros.

## Control Flow
The header contributes no behavior itself. Callers invoke `gm2_version`, presumably to print version information and optionally terminate based on `need_to_exit`.

## Dependencies
Depends on an implementation elsewhere in the frontend and on the caller agreeing on the meaning of the `need_to_exit` flag.

## Integration Points
This declaration is part of the gm2 frontend control surface used by driver or option-handling code when responding to version requests.

## Risks
Because the header carries only a declaration, semantic expectations are implicit. If the implementation changes side effects or exit behavior, callers have no local documentation to fall back on.

## Test/Build Signals
Build signal is successful linkage against the implementation object. Runtime validation should confirm both non-exiting and exiting version-report paths if both are expected to exist.
