# Research: sources/gcc/libgcc/config/visium/memcpy.h

## Purpose
This header declares the Visium-specific memcpy helper variants used by the corresponding implementation file and any callers that want width-specific entry points.

## Important APIs/Data Structures
It declares `__long_int_memcpy`, `__wrd_memcpy`, and `__byt_memcpy`, each taking destination, source, and element count parameters. There are no data structures beyond the use of `size_t`.

## Control Flow
The header has no runtime control flow. Its role is purely to publish function signatures consistently.

## Dependencies
It depends on `size_t` being available from the including context. The implementation dependency is `sources/gcc/libgcc/config/visium/memcpy.c`, which must stay signature-compatible with these declarations.

## Integration Points
`memcpy.c` includes this header, and any target runtime code that wants these helper names can include it as well. It forms the public declaration boundary for the width-specific copy routines.

## Risks
Because the header is tiny, the main risk is silent divergence between declarations and implementation names or parameter interpretation. The lack of additional comments means readers must infer that `n` counts elements in the selected width-specific routine.

## Test/Build Signals
The file's main build signal is successful inclusion and type-checking against `memcpy.c`. There are no independent tests or guards beyond normal C compilation.
