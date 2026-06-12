# Research: sources/gcc/libgcc/config/pa/linux-atomic.c

## Purpose
This file implements Linux-specific PA-RISC `__sync_*` atomic builtins across 1-, 2-, 4-, and selected 8-byte operations using kernel light-weight synchronization helpers.

## Important APIs/Data Structures
Core primitives are `__kernel_cmpxchg` for 32-bit words and `__kernel_cmpxchg2` for wider or subword cases. Macro families generate `__sync_fetch_and_*`, `__sync_*_and_fetch`, compare-and-swap, lock-test-and-set, and lock-release routines for `u8`, `u16`, `u32`, and `u64`. `atomic_load_*` helpers provide width-specific loads, including a special floating-register sequence for 64-bit loads on 32-bit hard-float builds.

## Control Flow
All mutating operations use retry loops: atomically load the current value, compute a replacement, invoke the relevant kernel CAS helper, and repeat on `-EBUSY` or equivalent failure. The subword and 64-bit APIs are generated uniformly through macros, while 4-byte paths call the narrower helper directly. Non-LP64 builds additionally synthesize `__sync_lock_load_8` by performing a compare-exchange of a value with itself.

## Dependencies
The file depends on PA Linux kernel LWS call conventions, inline assembly invoking the kernel helper entry, PA memory-ordering assumptions, ABI width macros like `__LP64__`, and optional hard-float register moves for 64-bit loads.

## Integration Points
These hidden libgcc routines back GCC legacy atomic builtins on PA Linux, especially where the compiler needs runtime support rather than inline sequences.

## Risks
The comments note that full 64-bit support is still limited despite some generated `u64` routines. Correctness depends on the exact kernel helper ABI and error reporting. The code also assumes out-of-order PA-RISC machines require careful synchronization, so any missing barrier or load hazard could create subtle memory-order bugs.

## Test/Build Signals
Signals include assembly of the kernel-helper call sequences, presence of all generated symbols, and runtime stress tests for widths 1/2/4/8, especially on 32-bit hard-float systems and under contention. Kernel-helper incompatibilities would show up as persistent CAS failures or wrong old-value returns.
