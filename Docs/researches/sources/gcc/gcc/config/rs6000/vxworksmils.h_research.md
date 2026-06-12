# Research: sources/gcc/gcc/config/rs6000/vxworksmils.h

## Purpose
This header is a small VxWorks MILS-specific override that specializes stack-check protection for the PowerPC backend.

## Important APIs/Data Structures
- It overrides `STACK_CHECK_PROTECT` to `4096`.

## Control Flow
Like `vxworksae.h`, this file is pure preprocessor override logic. It assumes an existing VxWorks target configuration and replaces the inherited stack-protection reservation with a fixed 4 KiB value.

## Dependencies
- The header depends on the base VxWorks stack-checking configuration already being active.
- Its effect is consumed by GCC stack probing and exception/handler reserve logic outside this file.

## Integration Points
- The file plugs into the same stack-check path as the generic VxWorks configuration, but narrows the reserve requirement for the MILS runtime variant.

## Risks
- The override is easy to lose if target include layering changes.
- Errors would be hard to catch with normal compile-only validation because the macro only matters under stressed stack conditions.

## Test/Build Signals
- Successful builds provide little direct evidence because the header has no visible user-facing API.
- Runtime or low-level stack-check tests are the real signal for whether the 4 KiB reserve is adequate on MILS systems.
