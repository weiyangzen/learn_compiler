# Research: sources/gcc/gcc/m2/mc-boot/GStorage.cc

## Purpose
`GStorage.cc` is a thin Modula-2-facing wrapper around the lower-level system storage allocator.

## Important APIs/Data Structures
It exports `Storage_ALLOCATE`, `Storage_DEALLOCATE`, `Storage_REALLOCATE`, and `Storage_Available`. There is no local persistent state.

## Control Flow
Each exported routine immediately forwards to the corresponding `SysStorage_*` function. `_M2_Storage_init` and `_M2_Storage_fini` are empty.

## Dependencies
The sole substantive dependency is `GSysStorage.h`, plus the generated runtime scaffolding.

## Integration Points
Modules such as `GRTExceptions.cc` and `GRTint.cc` allocate runtime objects through this layer instead of calling the system allocator directly. That keeps the generated runtime surface uniform and swappable.

## Risks
All allocator semantics, failure policy, and size accounting are delegated to `SysStorage`. Callers must pass the same sizes back to `DEALLOCATE`, so mismatches become runtime bugs rather than type errors.

## Test/Build Signals
This file is mostly an ABI adapter. The practical build signal is whether all allocator users link against a consistent `SysStorage` implementation.
