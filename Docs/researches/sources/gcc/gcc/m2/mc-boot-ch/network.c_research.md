# Research: sources/gcc/gcc/m2/mc-boot-ch/network.c
## Purpose
This file implements the byte-order conversion wrappers declared in `Gnetwork.h`.

## Important APIs/Data Structures
It exports `network_htons` and `network_htonl`. There are no local data structures.

## Control Flow
Each function immediately forwards to the host `htons` or `htonl` and returns the converted value.

## Dependencies
It includes `Gnetwork.h`, `config.h`, and `system.h`, and relies on the host networking headers brought in transitively by the system setup.

## Integration Points
This is the implementation companion to `Gnetwork.h`. It is intended for protocol code generated from Modula-2 that needs portable host-to-network conversion without naming libc symbols directly.

## Risks
The wrapper surface is intentionally tiny and one-way only. Any consumer needing reverse conversion or wider integer widths must add more runtime support elsewhere.

## Test/Build Signals
Successful compilation/linking against the host networking stack is the core build signal. There are no assertions, init hooks, or tests in the implementation.
