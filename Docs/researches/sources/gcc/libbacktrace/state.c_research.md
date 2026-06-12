# Research: sources/gcc/libbacktrace/state.c

## Purpose
Constructs the shared `backtrace_state` object that all later libbacktrace operations use.

## Important APIs and Data Structures
- `backtrace_create_state` is the sole exported function.
- It initializes a stack `init_state`, then allocates and copies a persistent `struct backtrace_state`.
- Uses `BACKTRACE_SUPPORTS_THREADS`-related configuration through `HAVE_SYNC_FUNCTIONS`.

## Control Flow
The function rejects threaded mode when atomic sync builtins are unavailable, zeroes a temporary state, records `filename` and `threaded`, allocates storage through `backtrace_alloc`, and copies the initialized template into the heap-backed object. No format-specific initialization happens yet.

## Dependencies
Depends on `backtrace_alloc` from the allocator layer and on internal struct definitions in `internal.h`.

## Integration Points
Every test and high-level API path in the selected files begins by calling this constructor. Later loaders populate function pointers and caches inside the returned state lazily.

## Risks
Because allocation happens using a partially initialized temporary state, allocator code must tolerate an empty freelist and zeroed locks. Misconfigured thread support fails at runtime through the user-supplied error callback rather than at compile time.

## Test/Build Signals
Most tests create a state before doing anything else, so successful startup is implicitly covered everywhere. `test_format.c` is effectively a smoke test for the externally visible constructor signature and linkability.
