# Research: sources/gcc/libgcc/config/visium/moddi3.c

## Purpose
This file is a thin build wrapper that selects the Visium `__moddi3` implementation from the shared `lib2funcs.c` source.

## Important APIs/Data Structures
Its only intended exported API is `__moddi3`, enabled by defining `L_moddi3` before including `lib2funcs.c`. All substantive helper types and arithmetic macros live in the included implementation.

## Control Flow
The file has no independent runtime flow. Its behavior is entirely preprocess-time selection of the signed 64-bit remainder routine in `lib2funcs.c`.

## Dependencies
It depends directly on `sources/gcc/libgcc/config/visium/lib2funcs.c` and that file's GCC target headers. On its own it is just a selector shim.

## Integration Points
Libgcc can compile this wrapper into a translation unit that exports `__moddi3` only, even though the logic lives in the shared implementation file. That matches libgcc's symbol-by-symbol build style.

## Risks
Any change to the shared implementation changes this wrapper's semantics immediately. The wrapper itself adds no protection against accidental inclusion of the wrong routine set.

## Test/Build Signals
The defining signal is the presence of `#define L_moddi3` followed by the include. Runtime verification comes from signed 64-bit modulo tests against the produced `__moddi3` symbol.
