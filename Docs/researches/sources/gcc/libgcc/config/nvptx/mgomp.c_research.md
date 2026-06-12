# Research: sources/gcc/libgcc/config/nvptx/mgomp.c

## Purpose
This file defines shared memory support arrays needed by the NVPTX `-mgomp` multilib for soft-stack and uniform-SIMT operation.

## Important APIs/Data Structures
The exported shared objects are `void *__nvptx_stacks[32]` and `unsigned __nvptx_uni[32]`, guarded by `__nvptx_softstack__` and `__nvptx_unisimt__`.

## Control Flow
There is no executable code. The file conditionally instantiates the shared arrays only when both feature macros are present.

## Dependencies
It depends on NVPTX variable attributes `shared` and `nocommon`, and on compile-time feature macros selecting the relevant multilib.

## Integration Points
The symbols are consumed by offloading startup code and constructor wrapper kernels, and they mirror the definitions in `crt0.c` for non-offloading compilation.

## Risks
Because the same symbols are also defined elsewhere for different build modes, consistency of sizes and attributes is critical. Any mismatch with compiler-emitted declarations or with `crt0.c` would break runtime assumptions.

## Test/Build Signals
The main signals are correct symbol emission only in the intended multilib and successful linking with code that references the shared arrays.
