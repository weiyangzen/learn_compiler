# Research: sources/gcc/libgcc/config/aarch64/heap-trampoline.c

## Purpose
This file implements heap-allocated nested-function trampolines for AArch64, replacing stack trampolines with executable heap pages and per-thread trampoline pools.

## Important APIs/Data Structures
Key APIs are `__gcc_nested_func_ptr_created` and `__gcc_nested_func_ptr_deleted`. Important data structures are `struct aarch64_trampoline` holding instruction bytes plus `func_ptr` and `chain_ptr`, and `struct tramp_ctrl_data`, which tracks a page of trampolines, remaining capacity, and the previous pool block.

## Control Flow
Creation lazily allocates a per-thread control block and executable page, grows the pool chain when full, copies the platform-specific trampoline instruction template, writes the target function and static chain pointers, flushes the instruction cache, and stores the trampoline address into the destination pointer. Deletion increments the free count and tears down an exhausted top-of-stack pool page when it becomes fully unused and has a parent block.

## Dependencies
It depends on `mmap`, `munmap`, `malloc`, `free`, `__builtin___clear_cache`, and on Apple optionally requiring `pthread_jit_write_protect_np` for `MAP_JIT`.

## Integration Points
These routines are part of GCC’s nested-function runtime support and are selected when AArch64 heap trampolines are enabled. They complement `sync-cache.c`, which provides generic cache coherence helpers elsewhere in the target.

## Risks
The implementation uses RWX or JIT-enabled executable mappings, which are security-sensitive and platform-dependent. Deletion is stack-like rather than arbitrary free-list based, so incorrect pairing of create/delete calls would corrupt pool accounting.

## Test/Build Signals
Good signals are successful executable-page allocation on Linux/Hurd/Apple, correct cache invalidation after patching instructions, and nested-function pointers invoking the right target with the right static chain across multiple allocations and deallocations.
