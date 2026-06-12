# Research: sources/cmake/Utilities/cmcppdap/src/rwmutex.h

## Purpose
This header implements a lightweight reader/writer mutex and RAII guard types used inside cppdap runtime code. It provides a simple shared-read, exclusive-write primitive without taking a C++17 `shared_mutex` dependency.

## Important APIs/Data Structures
Core types are `dap::RWMutex`, `dap::RLock`, and `dap::WLock`. `RWMutex` tracks `readLocks`, `pendingWriteLocks`, a `std::mutex`, and a `std::condition_variable`. The lock API is `lockReader()`, `unlockReader()`, `lockWriter()`, and `unlockWriter()`.

## Control Flow
Reader acquisition increments `readLocks` under the internal mutex and does not block pending readers. Writer acquisition takes the mutex, waits until `readLocks == 0` if necessary, then intentionally retains ownership by calling `lock.release()`. `unlockWriter()` notifies another waiting writer when present and manually unlocks the underlying mutex. The RAII wrappers acquire in their constructors and release in destructors, with move support to transfer ownership.

## Dependencies
The implementation depends only on `<condition_variable>` and `<mutex>`. It is used by other cppdap internals rather than by public protocol types.

## Integration Points
`socket.cpp` uses `RLock` and `WLock` to coordinate socket state across `read`, `write`, `close`, and `accept/connect` operations. The dedicated `rwmutex_test.cpp` file validates both exclusivity and the intended interaction between readers and writers.

## Risks
This is a very small custom synchronization primitive, so correctness depends on its invariants remaining simple. Readers are not blocked by pending writers, which can allow writer starvation under sustained read load. `lockWriter()` intentionally leaves the mutex locked across the caller’s critical section, so misuse outside the RAII wrappers would be easy.

## Test/Build Signals
`rwmutex_test.cpp` is the direct validation signal and covers exclusive writers, readers blocked by a writer, and writers blocked by active readers. The header is inline-only, so build failures would surface wherever it is included.
