# Research: sources/gcc/libgcc/config/nds32/linux-atomic.c

## Purpose
This file implements Linux-specific NDS32 `__sync_*` atomic builtins for 1-, 2-, and 4-byte objects using a kernel compare-exchange helper and explicit memory synchronization.

## Important APIs/Data Structures
The core primitive is `__kernel_cmpxchg(int oldval, int newval, int *mem)`, implemented with `llw/scw` plus `msync`. Macro families generate `__sync_fetch_and_*`, `__sync_*_and_fetch`, `__sync_val_compare_and_swap_*`, `__sync_bool_compare_and_swap_*`, `__sync_lock_test_and_set_*`, and `__sync_lock_release_*` for widths 1, 2, and 4. Subword updates use aligned word pointers plus `mask` and `shift` values derived from pointer alignment and endianness.

## Control Flow
Every mutating API follows a retry loop: load the current value with `__atomic_load_n`, compute a new value, attempt `__kernel_cmpxchg`, and repeat on failure. Subword operations read-modify-write the containing 32-bit word and then extract either the old or new subfield depending on the API. Lock release emits a full `__builtin_nds32_msync_all()` before storing zero.

## Dependencies
The implementation depends on Linux kernel helper semantics, NDS32 inline assembly support, `__ATOMIC_SEQ_CST` loads, builtins for memory synchronization, and endianness macros such as `__NDS32_EL__`.

## Integration Points
These routines back GCC's legacy `__sync_*` builtins on NDS32 Linux when the compiler cannot inline an atomic sequence itself. The visibility is hidden so libgcc can supply internal runtime entry points without exporting a wide ABI surface.

## Risks
The file explicitly lacks 64-bit support. Subword atomics assume neighboring bytes in the same 32-bit word are accessible and stable enough for retry loops. Correctness also depends on the exact return convention of `__kernel_cmpxchg` and on matching big-endian versus little-endian shift calculations.

## Test/Build Signals
Good signals are successful compilation of the inline assembly, symbol emission for all generated widths and operations, and runtime stress tests for contention, subword alignment, and release ordering. A missing or incompatible kernel helper would show up as systematic CAS failure or incorrect retry behavior.
