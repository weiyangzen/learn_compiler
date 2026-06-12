# Research: sources/gcc/gcc/config/i386/vxworksae.h

## Purpose
This header applies the VxWorks AE-specific override for stack checking on i386. It is a narrow configuration delta layered on top of the broader VxWorks target settings.

## Important APIs/Data Structures
The only substantive definition is `STACK_CHECK_PROTECT`, which is undefined and reset to `4096`. That value documents the amount of reserved stack space required for a possible last-chance handler.

## Control Flow
There is no executable flow. The file is a single-target-policy override that replaces the inherited stack-protection constant.

## Dependencies
The header depends on the broader VxWorks target configuration stack, especially the default `STACK_CHECK_PROTECT` definition supplied elsewhere such as `sources/gcc/gcc/config/i386/vxworks.h`.

## Integration Points
GCC's stack checking logic consumes `STACK_CHECK_PROTECT`, so this file affects how much stack space the compiler reserves or assumes during stack probing for the VxWorks AE target variant.

## Risks
Although the file is small, an incorrect protect size would directly affect overflow handling reliability. Because it is just an override macro, regressions can be easy to miss unless AE-specific stack-check tests exist.

## Test/Build Signals
The explicit comment about probing-based stack checking and last-chance-handler space is the main signal. Validation comes from VxWorks AE target builds and stack-check runtime tests rather than from any local code path.
