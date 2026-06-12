# Research: sources/gcc/gcc/config/vxworks/math.h

## Purpose
This wrapper routes `<math.h>` through the shared VxWorks `_yvals-wrapper.h` compatibility layer so the system header sees the expected `yvals` setup in C++ environments.

## Important APIs/data structures
- Include guard `__GCC_MATH_H`.
- `__HEADER_TO_WRAP <math.h>`.

## Control flow
No local branching exists. The file delegates inclusion behavior to `_yvals-wrapper.h` after naming the wrapped system header.

## Dependencies
It depends on `_yvals-wrapper.h` and the system `<math.h>`.

## Integration points
This wrapper participates in the GCC fixed-header layer for VxWorks and complements `vxworks-predef.h`’s floating-point predefined macros by making the system math header consumable under GCC/libstdc++.

## Risks
Any incompatibility is inherited from the shared wrapper strategy. If future VxWorks math headers need different treatment than other wrapped headers, this one-file delegation could become too coarse.

## Test/build signals
C++ compile tests including `<math.h>` or headers that transitively require it are the clearest signal. Successful symbol exposure without Dinkumware/G++ conflicts indicates the wrapper path is correct.
