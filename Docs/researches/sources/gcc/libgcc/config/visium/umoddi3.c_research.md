# Research: sources/gcc/libgcc/config/visium/umoddi3.c

## Purpose
This file is the unsigned 64-bit remainder wrapper for Visium. It selects `__umoddi3` from the shared `lib2funcs.c` implementation.

## Important APIs/Data Structures
The exported API is `__umoddi3`, enabled by defining `L_umoddi3`. All underlying arithmetic types and helper macros are borrowed from the included implementation source.

## Control Flow
The wrapper contains no runtime logic. It only chooses the `__umoddi3` branch in `lib2funcs.c` at preprocess time.

## Dependencies
It depends entirely on `sources/gcc/libgcc/config/visium/lib2funcs.c` and its transitive headers. The wrapper itself is intentionally trivial.

## Integration Points
This source exists so libgcc can emit the unsigned remainder helper separately from the shared division implementation while still reusing one code body.

## Risks
The wrapper is harmless on its own, but it hides all semantics inside another file. Any bug or ABI change in the shared implementation affects `__umoddi3` immediately.

## Test/Build Signals
Its main signal is the selector macro `L_umoddi3`. Real validation is through unsigned 64-bit modulo coverage against the produced helper symbol.
