# Research: sources/gcc/libatomic/config/nvptx/lock.c

## Purpose
Implements the simplest possible software lock for NVPTX libatomic fallback operations: one global spin lock shared by all addresses and sizes.

## Important APIs/Data Structures
- `static int atomic_lock` is the sole lock state.
- `libat_lock_n` spins with `__sync_lock_test_and_set`.
- `libat_unlock_n` releases with `__sync_lock_release`.
- `libat_lock_1` and `libat_unlock_1` are thin wrappers around the `*_n` APIs.

## Control Flow
`libat_lock_n` repeatedly attempts to set `atomic_lock` to 1 until it observes the previous value was 0. `libat_unlock_n` clears the lock. The pointer and size parameters are explicitly unused, so every fallback atomic operation contends on the same serialization point regardless of address.

## Dependencies
- `libatomic_i.h`.
- GCC legacy `__sync_*` atomic builtins.
- NVPTX host configuration, which wraps the single-address forms as protection hooks.

## Integration Points
The file is the software fallback backend for NVPTX targets. Any generic libatomic operation that cannot be implemented lock-free eventually routes through these functions via `config/nvptx/host-config.h`.

## Risks
The global lock guarantees correctness but destroys parallelism for unrelated addresses. Busy-wait spinning is also a poor fit if the execution environment can deadlock or starve while holding the lock. Because the file is adapted from libgomp atomic helpers, it inherits assumptions about the availability and semantics of `__sync_lock_test_and_set` on NVPTX.

## Test/Build Signals
Builds should succeed anywhere NVPTX supports the `__sync_*` builtins. Useful runtime signals are fallback atomic correctness under high contention and confirmation that address and size arguments truly do not affect behavior.
