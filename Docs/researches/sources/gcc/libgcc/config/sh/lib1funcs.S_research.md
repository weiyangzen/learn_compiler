# Research: sources/gcc/libgcc/config/sh/lib1funcs.S

## Purpose
Contains the main SuperH assembly implementation of low-level libgcc helper routines such as memory moves, arithmetic support, cache management, and CPU-specific runtime sequences.

## Important APIs/Data Structures
- Assembly labels/entrypoints: L_movmem_2mod4_end, L_movmem_loop, L_movmem_start_even, hiset, div0, trivial, L1, L2, .Lots.
- Key macros/constants: NO_FPSCR_VALUES, WAYS, WAY_SIZE, L_LSB, L_LSWMSB, L_MSWLSB.
- Included headers: "lib1funcs.h".

## Control Flow
Control flow is expressed entirely through assembly section fragments and labels such as L_movmem_2mod4_end, L_movmem_loop, L_movmem_start_even, hiset, div0, trivial, L1, L2, .Lots.

## Dependencies
- Direct headers: "lib1funcs.h".

## Integration Points
- Assembled into libgcc or CRT objects where the linker concatenates its section fragments with neighboring objects.
- Publishes labels/symbols such as L_movmem_2mod4_end, L_movmem_loop, L_movmem_start_even, hiset, div0, trivial, L1, L2, and 1 more that other startup code, linker scripts, or unwinders rely on.

## Risks
- Assembly is tightly coupled to ABI, relocation, and calling-convention details; small target changes can silently break runtime behavior.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
