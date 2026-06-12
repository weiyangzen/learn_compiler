# Research: sources/gcc/libgcc/config/arm/freebsd-atomic.c

## Purpose
Implements FreeBSD-specific ARM EABI atomic builtins for older ARM systems, using restartable atomic sequences (RAS) when exclusive-load/store instructions are unavailable.

## Important APIs/Data Structures
Exports hidden implementations of `__sync_synchronize`, `__sync_lock_test_and_set_N`, `__sync_lock_release_N`, `__sync_val_compare_and_swap_N`, `__sync_bool_compare_and_swap_N`, `__sync_fetch_and_{add,and,or,sub,xor}_N`, and `__sync_{add,and,or,sub,xor}_and_fetch_N` for widths 1, 2, and 4. Key constants are `ARM_TP_ADDRESS` and `ARM_RAS_START`, which locate the kernel-supported RAS control words.

## Control Flow
For architectures with native barrier support, `__sync_synchronize` emits `dmb` or `mcr` barriers; otherwise it degrades to a memory-clobbering `nop`. On older architectures, macro-generated helpers install a restartable atomic sequence window, perform a load/modify/store or CAS operation, tear down the RAS markers, and return either the old or new value depending on the builtin variant.

## Dependencies
Depends on FreeBSD ARM kernel support for restartable atomic sequences, `<sys/types.h>`, architecture feature macros, and GCC builtin naming conventions. Newer ARM architectures are expected to get compiler-supported atomics elsewhere, leaving this file mainly for older targets.

## Integration Points
This file backs the legacy `__sync_*` builtin family on FreeBSD/ARM when the compiler cannot emit native exclusives-based atomics. It integrates with kernel thread-pointer/RAS conventions rather than with generic libatomic runtime code.

## Risks
Atomic correctness depends on kernel cooperation with the RAS markers at fixed memory addresses, so platform mismatches would silently break atomicity. The macro-generated assembly is repetitive and powerful, which raises the risk of width-specific bugs or maintenance mistakes affecting many exported symbols.

## Test/Build Signals
Architecture guards determine whether the RAS-based implementations are built at all. Runtime validation should stress concurrent compare-and-swap and fetch-op loops on supported FreeBSD/ARM systems, plus barrier-ordering tests around `__sync_synchronize`.
