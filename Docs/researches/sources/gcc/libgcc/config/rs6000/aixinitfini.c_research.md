# Research: sources/gcc/libgcc/config/rs6000/aixinitfini.c

## Purpose
Creates `_GLOBAL__AIXI_shr_o` and `_GLOBAL__AIXD_shr_o` symbols in static `libgcc.a` to match the symbols that `collect2` synthesizes for shared libgcc on AIX.

## Important APIs/data structures
- Exports `_GLOBAL__AIXI_shr_o` and `_GLOBAL__AIXD_shr_o`.

## Control flow
- Both functions simply return; their value is the presence of the symbols, not runtime work.

## Dependencies
- No extra headers; behavior is defined by AIX link-time conventions.

## Integration points
- Allows `libstdc++.a` to resolve the expected AIX init/fini symbols when linking statically against `libgcc.a`.

## Risks
- The main risk is ABI naming drift with AIX/collect2 expectations.

## Test/build signals
- Best validated by static AIX link scenarios using `-static-libgcc -static-libstdc++`.

