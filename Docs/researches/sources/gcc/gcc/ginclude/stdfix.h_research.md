# Research: sources/gcc/gcc/ginclude/stdfix.h

## Purpose
This header implements `<stdfix.h>` for ISO TR 18037 fixed-point extensions. It exposes the keyword spellings and the precision/range macros for signed and unsigned fixed-point types supported by GCC.

## Important APIs/Data Structures
- Keyword aliases: `fract`, `accum`, `sat` mapped to `_Fract`, `_Accum`, `_Sat`.
- Extensive macro families describing fractional bits, integer bits, minima, maxima, and epsilon values for `SFRACT_*`, `USFRACT_*`, `FRACT_*`, `UFRACT_*`, `LFRACT_*`, `SACCUM_*`, `ACCUM_*`, `LACCUM_*`, and GCC extension long-long variants.

## Control Flow
There is no runtime behavior. The file undefines any previous spellings and repopulates the public interface from compiler predefined macros such as `__SFRACT_FBIT__`, `__ACCUM_MAX__`, and similar target-provided fixed-point descriptors.

## Dependencies
It depends on GCC fixed-point language support and the associated predefined macros for each fixed-point flavor. There are no local includes.

## Integration Points
This is an installed header for C environments that enable embedded/fixed-point extensions. The header's content mirrors the compiler's target-specific fixed-point capabilities rather than inventing values locally.

## Risks
Support is only as complete as the target's fixed-point macro set. Some macros are marked as GCC extensions, so portability to non-GCC compilers or non-supporting targets is limited. Because there are many related macro families, omissions or mismatches are easy to introduce when target support evolves.

## Test/Build Signals
Preprocessor and compile tests should confirm that the macro set matches target capabilities. Execution tests are secondary; the primary signal is whether the compiler and header agree on fixed-point type availability and constants.
