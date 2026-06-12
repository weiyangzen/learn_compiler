# Research: sources/gcc/libgcc/config/gcn/gthr-gcn.h

## Purpose
This header provides the `__gthread` threading abstraction for AMD GCN, intentionally supporting only a minimal mutex-oriented subset suitable for libraries like libgfortran while rejecting unsupported TLS/recursive-threading features.

## Important APIs/Data Structures
- Defines the standard `__gthread_*` typedefs and initialization constants.
- Implements inline functions such as `__gthread_active_p`, `__gthread_once`, key create/delete/get/set operations, and mutex lock/trylock/unlock routines.
- Recursive mutex operations explicitly return `-1`.

## Control Flow
- `__gthread_active_p` always returns `1` so callers use locking paths.
- Key/TLS functions mostly report failure because dynamic TLS is not supported.
- Mutex lock/trylock/unlock rely on `__sync_lock_test_and_set` and `__sync_lock_release`.

## Dependencies
- Depends on the presence of atomic builtins for lock operations.
- Explicitly rejects `_LIBOBJC` use with a preprocessor error.

## Integration Points
- Consumed by libgcc/libstdc++/libgfortran code that targets the `__gthread` abstraction on GCN.
- Works with the target atomic runtime instead of a full POSIX thread implementation.

## Risks
- Returning `1` from `__gthread_active_p` while not supporting TLS is a deliberate design choice that causes unsupported features to fail loudly; callers must be prepared.
- Recursive mutex and TLS users will get runtime failure semantics rather than full support.

## Test/Build Signals
- Build-time integration with `__gthread` consumers is important.
- Runtime signals are simple lock/unlock behavior and expected failure of unsupported TLS features.
