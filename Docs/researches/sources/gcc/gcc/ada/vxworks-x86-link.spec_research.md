# Research: sources/gcc/gcc/ada/vxworks-x86-link.spec

## Purpose
This GCC specs fragment injects VxWorks x86 RTP library search paths, with separate handling for simulator and non-simulator builds.

## Important APIs/data structures
- Defines a `*lib:` stanza conditioned on `%{mrtp:%{!shared:...}}`.
- Branches on `%{vxsim:...}` vs `%{!vxsim:...}` to choose simulator (`simpentium`) or hardware (`pentium`) library directories.
- Emits two `-L` candidates in each branch under `WIND_BASE`.

## Control flow
- During GCC specs expansion, RTP non-shared builds append the simulator or hardware search paths depending on whether `-vxsim` is present.

## Dependencies
- Depends on GCC specs processing, `WIND_BASE`, and VxWorks x86 installation directory layout.

## Integration points
- Influences linker search order for Ada/GCC x86 VxWorks RTP builds.
- Encodes a target-selection policy external to normal makefiles.

## Risks
- Directory names are installation-specific and may age poorly across VxWorks releases.
- Incorrect `vxsim` detection would point the linker at the wrong runtime libraries.

## Test/build signals
- No standalone tests; successful simulator and hardware RTP links are the relevant signals.
- The dual-branch spec is small enough that breakage would usually be discovered only during target-specific link attempts.
