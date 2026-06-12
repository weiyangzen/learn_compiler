# Research: sources/gcc/libgcc/config/ft32/sfp-machine.h

## Purpose
This header customizes GCC's generic soft-fp framework for FT32.

## Important APIs/Data Structures
- Defines word sizes/types, `CMPtype`, multiply/divide kernels, NaN policy macros, endianness, and a `strong_alias` helper.

## Control Flow
- There is no runtime logic; the header shapes the generated code from generic soft-fp templates at compile time.

## Dependencies
- Intended for inclusion by soft-fp sources.
- Requires the surrounding soft-fp macro environment and GCC alias support.

## Integration Points
- Supports FT32 floating helper generation and must agree with the ABI used by `ft32/lib1funcs.S` and any generic soft-fp sources.

## Risks
- Alias and compare-return configuration errors would surface as subtle ABI mismatches.
- The comments note that some settings were "not checked," which suggests historical uncertainty.

## Test/Build Signals
- Build success of FT32 soft-fp sources and floating regression tests are the main signals.
