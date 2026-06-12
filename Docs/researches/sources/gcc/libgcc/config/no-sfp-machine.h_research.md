# Research: sources/gcc/libgcc/config/no-sfp-machine.h

## Purpose
This is a dummy placeholder header for targets that do not need a target-specific `sfp-machine.h`.

## Important APIs/Data Structures
It defines no APIs, types, or macros beyond the file's existence as a selectable include target.

## Control Flow
There is no executable logic. The only control-flow effect is in the build system: inclusion of this file means generic soft-fp code proceeds without target overrides from a real machine header.

## Dependencies
The file is standalone and intentionally minimal.

## Integration Points
Build logic can point target configurations at this file to satisfy include expectations without supplying any custom soft-fp machine definitions.

## Risks
Using this header for a target that actually needs custom word-size, endian, rounding, or NaN policy hooks would produce compile failures or incorrect generic defaults elsewhere. Its safety depends entirely on the surrounding target configuration.

## Test/Build Signals
The main signal is that targets selecting this file still compile the intended soft-fp sources successfully. Any missing macro errors in generic soft-fp code would indicate that a real machine header was required.
