# Research: sources/gcc/libgcc/config/gthr-vxworks.h

## Purpose
Declares the VxWorks-specific GCC threading backend, covering mutexes, once control, TLS, optional condition variables, and optional C++11 thread support under version guards.

## Important APIs/Data Structures
- `__TAS` abstracts the VxWorks test-and-set primitive across RTP/kernel variants.
- Inline mutex helpers wrap `SEM_ID` semaphores.
- Conditional declarations expose TLS, condition, timed-lock, and thread-management APIs.

## Control Flow
The header selects low-level atomic and semaphore conventions first, then conditionally enables richer thread features according to VxWorks version and build mode.

## Dependencies
Depends on VxWorks headers, version macros, and the companion out-of-line `gthr-vxworks*.c` files.

## Integration Points
It is the canonical `gthr.h` backend for VxWorks and defines the ABI consumed by all companion implementation files.

## Risks
Version-gated behavior is easy to skew across VxWorks releases, and a wrong primitive choice can compile while violating runtime semantics.

## Test/Build Signals
Build signal is correct feature gating for mutex-only versus cond/thread-capable targets. Runtime signal is end-to-end mutex/TLS/thread validation on supported VxWorks versions.
