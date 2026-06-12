# Research: sources/gcc/gcc/m2/mc-boot/GSelective.h

## Purpose
`GSelective.h` declares the runtime wrapper around `select(2)`-style file-descriptor sets and timeval objects.

## Important APIs/Data Structures
The interface uses opaque `Selective_SetOfFd` and `Selective_Timeval` handles. It exports set lifecycle and mutation functions, timeval lifecycle and mutation functions, raw character I/O helpers for file descriptors, `Selective_Select`, `Selective_MaxFdsPlusOne`, and `Selective_GetTimeOfDay`.

## Control Flow
There is no implementation logic in the provided file. The API suggests that callers construct temporary set/time objects, populate them, call `Selective_Select`, then query or destroy the objects afterward.

## Dependencies
The header includes `GSYSTEM.h`.

## Integration Points
`GRTint.cc` is the main visible consumer in this subset. It uses the opaque handles to build select sets, represent timer deadlines, and query wall-clock time without depending directly on libc structs.

## Risks
The abstraction is intentionally platform-neutral but weakly typed because both core handles are `void *`. Memory ownership, allocation failure behavior, and whether the wrapper normalizes `select` quirks all depend on the unseen implementation.

## Test/Build Signals
This file is a declaration contract only. Build validation comes from downstream users such as `GRTint.cc` compiling and linking against the corresponding implementation.
