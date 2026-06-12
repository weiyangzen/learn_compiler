# Research: sources/gcc/libgcc/config/gcn/crt0.c

## Purpose
This file supplies the AMD GCN startup/finalization runtime skeleton, including a dummy `_start`, init/fini-array kernels, and weak `__cxa_finalize` compatibility glue for offload/device execution.

## Important APIs/Data Structures
- Exports `_start`, weak `__GCC_offload___cxa_finalize`, and HSA kernel entry points `_init_array` and `_fini_array`.
- Uses linker-provided arrays `__preinit_array_*`, `__init_array_*`, and `__fini_array_*`.
- `__dso_handle` is hardwired to `0` because DSOs are not modeled here.

## Control Flow
- `_start` exists only to silence linker warnings.
- In the newlib variant, `_init_array` and `_fini_array` delegate to `__libc_init_array` and `__libc_fini_array`.
- In the generic path, `_init_array` walks preinit and init callback arrays in forward order, while `_fini_array` first calls `__GCC_offload___cxa_finalize` and then runs fini callbacks in reverse order.

## Dependencies
- Depends on AMDGPU kernel attributes and linker-defined constructor arrays.
- Optionally depends on newlib through `USE_NEWLIB_INITFINI`.

## Integration Points
- Forms the CRT layer for AMD GCN offload/device programs built with GCC.
- Interfaces with libgomp or other offload runtimes that may override `__GCC_offload___cxa_finalize`.

## Risks
- Startup code is environment-specific and must match the offload runtime's expectations around kernel entry and array execution.
- The weak finalize compatibility path is intentionally minimal and may change once the referenced bug workaround is retired.

## Test/Build Signals
- Offload program startup/shutdown tests and constructor/destructor execution are the meaningful validation signals.
