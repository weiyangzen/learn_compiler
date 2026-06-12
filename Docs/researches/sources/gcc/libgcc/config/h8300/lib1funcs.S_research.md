# Research: sources/gcc/libgcc/config/h8300/lib1funcs.S

## Purpose
Contains the hand-written assembly runtime helpers for H8/300-family arithmetic, comparisons, division/modulo, and related low-level operations. It is the architecture-specific libgcc fallback layer for targets with limited native arithmetic instructions.

## Important APIs/Data Structures
- Register alias macros normalize 16-bit and extended-register naming across H8 subtypes.
- `LABEL`/`LABEL_DEF` and `L_*` feature macros let the build materialize only the requested helper symbols.
- The file contains conditional assembly bodies for compare, divide, modulo, conversion, and other arithmetic helpers.

## Control Flow
The file is organized as many preprocessor-selected helper bodies. Internal normalizing routines set up signed division/modulo state, unsigned cores perform the low-level arithmetic, and different `L_*` selections control which entry points are emitted in a particular object build.

## Dependencies
Depends on H8 assembler syntax, subtype predefines, and the libgcc build system recompiling the file with different `L_*` selectors.

## Integration Points
This is the main low-level arithmetic backend for H8 libgcc and is referenced by both compiler-generated calls and companion C helpers that deliberately defer plain-H8 behavior to assembly.

## Risks
Because one file multiplexes many helpers through preprocessor flags, misconfiguration can omit required symbols or change register-preservation behavior in hard-to-debug ways.

## Test/Build Signals
Build signal is the expected symbol set for each `L_*` instantiation. Runtime signal is broad arithmetic coverage, especially signed/unsigned division and comparison edge cases.
