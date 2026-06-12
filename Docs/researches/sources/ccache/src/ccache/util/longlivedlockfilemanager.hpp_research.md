# Research: sources/ccache/src/ccache/util/longlivedlockfilemanager.hpp
## Purpose
This header declares the manager responsible for keeping long-lived lock “alive” marker files fresh. It lets `LockFile` instances avoid being judged stale when legitimately held for extended periods.

## Important APIs/Data Structures
The public API is just `register_alive_file` and `deregister_alive_file`. On non-Windows builds the manager owns a worker thread, mutex, condition variable, stop flag, and a `std::set` of alive-file paths.

## Control Flow
The manager is lazy: thread startup is deferred until the first registration. Destruction shuts the thread down cleanly. All real keepalive behavior is implemented in `longlivedlockfilemanager.cpp`.

## Dependencies
The header uses `noncopyable.hpp`, `<thread>`, `<mutex>`, `<condition_variable>`, and `<set>`. The actual implementation is compiled out on Windows.

## Integration Points
`LockFile::make_long_lived` binds a lock to this manager. The class is an internal service object for stale-lock prevention rather than a general scheduling facility.

## Risks
Because it is compiled out on Windows, cross-platform callers must not rely on identical behavior. The service also depends on timestamp updates being a valid liveness signal for lock ownership.

## Test/Build Signals
Non-Windows builds should exercise registration, deregistration, and destruction with an active thread. `_WIN32` builds should still compile with the no-op layout.
