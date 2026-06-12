# Research: sources/gcc/libgcc/config/cris/arit.c

## Purpose
This file implements CRIS signed/unsigned divide and modulus helpers in C with target-aware tuning. The core algorithm reduces 32-bit division to a 31-bit worker that uses the CRIS `dstep` instruction and special-cases sign, overflow, and top-bit handling.

## Important APIs/Data Structures
Key structs/types: struct quot_rem, struct quot_rem ret;. Notable macros/constants: LZ(v), SIGNMULT(s,, DS.

## Control Flow
The worker `do_31div` handles the common unsigned 31-bit case, including divisor alignment, `dstep`-based quotient generation, and recovery of quotient/remainder from the final accumulator. The public signed and unsigned wrappers precondition top-bit and sign edge cases, call the worker, and then repair the sign or top-bit contribution in the result.

## Dependencies
Direct includes: #include "config.h".

## Integration Points
The libgcc build system slices the file into feature-specific objects using `L_*` preprocessor selections, so one source can back many different runtime entry points.

## Risks
The main risk is architectural coupling: these target-specific helpers are small, but they encode assumptions that are hard to validate outside their intended backend/runtime combination.

## Test/Build Signals
Build signal: libgcc compiles this source multiple times with different `L_*` selectors, so a successful target build should materialize the expected subset of helper symbols.
