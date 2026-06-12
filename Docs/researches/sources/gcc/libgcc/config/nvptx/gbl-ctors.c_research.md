# Research: sources/gcc/libgcc/config/nvptx/gbl-ctors.c

## Purpose
This file implements NVPTX global constructor and destructor support, replacing the dummy hook from `crt0.c` and adding offload kernel wrappers.

## Important APIs/Data Structures
Key APIs are `__gbl_ctors`, weak `__GCC_offload___cxa_finalize`, local helpers `__static_do_global_ctors` and `__static_do_global_dtors`, and entry kernels such as `__do_global_ctors__entry`, `__do_global_dtors__entry`, and the `__entry__mgomp` variants. It consumes `__CTOR_LIST__`, `__DTOR_LIST__`, and a constant `__dso_handle = 0`.

## Control Flow
Constructor execution reads the constructor count from `__CTOR_LIST__[0]` and invokes entries in reverse order. Destructor execution first calls `__GCC_offload___cxa_finalize(__dso_handle)` and then walks `__DTOR_LIST__` forward until a null terminator. `__gbl_ctors` runs constructors and registers destructors with `atexit`. The kernel wrappers initialize shared runtime arrays when needed and then call the same static constructor/destructor helpers.

## Dependencies
The file depends on `auto-target.h`, optional `stdlib.h`, `gbl-ctors.h`, `atexit`, toolchain-provided constructor/destructor lists, and NVPTX kernel/shared-variable attributes.

## Integration Points
It overrides the weak constructor hook used by `crt0.c`, supports both OpenACC and OpenMP offloading entry patterns, and exposes `__trigger_gbl_ctors` so the nvptx-tools linker can pull this file in when needed.

## Risks
Constructor ordering depends on the historical `__CTOR_LIST__` format, which is toolchain-sensitive. Offload wrappers assume specific shared-state conventions from `crt0.c` and `mgomp.c`. Missing `atexit` or alternate destructor-finalization mechanisms would change shutdown behavior.

## Test/Build Signals
Signals include successful linkage of constructor lists, correct pre-`main` constructor execution, correct destructor registration, and generation of the expected wrapper kernels for both `__nvptx_softstack__`/`__nvptx_unisimt__` and non-mgomp builds.
