# Research: sources/gcc/libatomic/config/mingw/lock.c

## Purpose
Implements the MinGW fallback lock table used by libatomic when an operation must serialize through software rather than a hardware atomic primitive.

## Important APIs/Data Structures
- `struct lock` stores a Windows `HANDLE mutex` plus cacheline padding to reduce interference between lock slots.
- `locks[NLOCKS]` is a statically allocated hash table of lock slots sized as `PAGE_SIZE / WATCH_SIZE`.
- `addr_hash(void *ptr)` maps an address to a slot based on `WATCH_SIZE`.
- `libat_lock_1`, `libat_unlock_1`, `libat_lock_n`, and `libat_unlock_n` are the exported locking APIs consumed by host-config wrappers and generic fallbacks.

## Control Flow
Single-address locking lazily creates a mutex for the hashed slot, then waits or releases it. Range locking computes how many watch regions the object spans, caps the count to `NLOCKS`, handles wraparound if the range crosses the end of the table, then locks or unlocks each covered slot in ascending hash order. Mutex handles are created on first use per slot.

## Dependencies
- Windows API via `<windows.h>`, especially `CreateMutex`, `WaitForSingleObject`, and `ReleaseMutex`.
- `libatomic_i.h` for common types and attributes.
- `config/mingw/host-config.h`, which wraps `libat_lock_1`/`unlock_1` as protection hooks.

## Integration Points
This file is the concrete software-serialization backend for MinGW libatomic. Generic multiword or otherwise unsupported atomic operations route here through `protect_start` or directly through `libat_lock_n`/`libat_unlock_n`.

## Risks
Mutex creation is racy because multiple threads can observe a null handle and call `CreateMutex`; the code tolerates the race functionally but may leak redundant handles. Address hashing means unrelated locations can contend on the same lock slot, reducing concurrency. The correctness comment depends on `PAGE_SIZE` not exceeding the runtime page size; if that assumption fails, aliasing between mappings could break serialization.

## Test/Build Signals
Build success on MinGW requires the Windows headers and HANDLE ABI. Useful runtime signals are fallback atomic tests spanning one slot, multiple contiguous slots, and wraparound across the lock table, along with stress tests for the lazy mutex creation path.
