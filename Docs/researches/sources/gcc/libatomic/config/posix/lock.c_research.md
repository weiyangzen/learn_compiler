# Research: sources/gcc/libatomic/config/posix/lock.c

## Purpose
Implements the default POSIX software lock table for libatomic fallback operations using padded `pthread_mutex_t` slots hashed by watched memory address.

## Important APIs/Data Structures
- `struct lock` contains a `pthread_mutex_t` and optional cacheline padding.
- `locks[NLOCKS]` is initialized statically with `PTHREAD_MUTEX_INITIALIZER`.
- `addr_hash(void *ptr)` hashes addresses by `WATCH_SIZE`.
- Exported APIs are `libat_lock_1`, `libat_unlock_1`, `libat_lock_n`, and `libat_unlock_n`.

## Control Flow
Single-address operations lock or unlock the hashed mutex directly. Range operations compute the number of watched regions touched by the object, cap it to the total number of slots, lock wrapped slots first if the range crosses the table boundary, then lock the remaining contiguous slots. Unlock follows the same slot order in reverse structure, but not reverse iteration, matching the same hashed span traversal.

## Dependencies
- `pthread.h` for mutex primitives.
- `libatomic_i.h` for shared types and attributes.
- `config/posix/host-config.h`, which exposes the single-address lock as generic protection hooks.

## Integration Points
This file is the baseline software-serialization backend reused by many non-Windows targets. Generic fallback atomics use the one-slot wrappers, while wider lock-based operations can call the `*_n` interfaces directly.

## Risks
The hash-table design trades correctness for contention: different addresses may alias to the same mutex, which is safe but reduces scalability. The range-locking strategy must stay consistent across all users to avoid deadlock; any caller that acquires slots in a different order would be dangerous. The correctness comment also relies on `PAGE_SIZE` not exceeding the runtime page size to avoid virtual-alias collisions.

## Test/Build Signals
The most relevant tests exercise multi-byte fallback atomics that span one, several, and wraparound lock slots. Threaded stress tests are useful for uncovering lock-order problems and false-contention performance regressions.
