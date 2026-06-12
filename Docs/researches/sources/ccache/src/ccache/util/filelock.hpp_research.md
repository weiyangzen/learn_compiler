# Research: sources/ccache/src/ccache/util/filelock.hpp
## Purpose
This header declares `util::FileLock`, a small RAII wrapper around an advisory lock held on an already-open file descriptor. It is a lower-level primitive than `LockFile`.

## Important APIs/Data Structures
State is just `m_fd` and `m_acquired`. Public operations are `acquire()`, `release()`, `acquired()`, move operations, and the destructor.

## Control Flow
The header keeps control flow simple: destruction releases only if previously acquired, and `acquired()` exposes the internal state bit. Actual lock acquisition and unlock mechanics live in `filelock.cpp`.

## Dependencies
The only direct dependency is `noncopyable.hpp`, reflecting that the wrapper is move-only and descriptor ownership must not be copied.

## Integration Points
`logging.cpp` uses `FileLock` to serialize writes to the log file across processes. Other utilities can wrap open descriptors when they need blocking exclusive locking without inventing a lockfile protocol.

## Risks
The abstraction only knows about a descriptor, not a path or lifecycle outside it. If callers misuse the underlying descriptor or close it elsewhere, the state bit can diverge from reality.

## Test/Build Signals
It is a lightweight declaration header; meaningful behavior is in the platform-specific implementation. Build coverage should validate both POSIX and Windows branches indirectly through `filelock.cpp`.
