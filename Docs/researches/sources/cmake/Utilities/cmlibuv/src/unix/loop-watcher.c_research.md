# Research: sources/cmake/Utilities/cmlibuv/src/unix/loop-watcher.c

## Purpose
Defines the small family of loop watcher handle types (`prepare`, `check`, `idle`) using one shared macro-generated implementation.

## Important APIs/data structures
- Macro `UV_LOOP_WATCHER_DEFINE(name, type)` expands into:
  - `uv_<name>_init`
  - `uv_<name>_start`
  - `uv_<name>_stop`
  - `uv__run_<name>`
  - `uv__<name>_close`
- Instantiated watcher families: `prepare`, `check`, `idle`.
- Uses per-loop intrusive queues like `loop->prepare_handles`, `loop->check_handles`, and `loop->idle_handles`.

## Control flow
- `uv_<name>_init` initializes the handle type and nulls the callback slot.
- `uv_<name>_start` validates a non-null callback, queues the handle on the corresponding loop queue if it is not already active, stores the callback, and marks the handle active.
- `uv_<name>_stop` removes the handle from the queue and clears active state.
- `uv__run_<name>` snapshots the loop queue into a temporary queue, then iterates by removing each node, reinserting it at the tail of the live queue, and invoking the callback. This allows callbacks to mutate loop state without corrupting iteration.
- `uv__<name>_close` is just stop-on-close behavior.

## Dependencies
- Generic handle lifecycle and queue primitives from `internal.h` / `uv.h`.
- The surrounding event loop in `loop.c` and run-loop code elsewhere decides when `uv__run_prepare`, `uv__run_check`, and `uv__run_idle` are invoked.

## Integration points
- These watchers are standard libuv loop phases used by higher-level runtimes to inject work before polling, after polling, or while idle.
- `loop.c` initializes the backing queues, and the main loop driver consumes the generated `uv__run_*` functions.

## Risks
- The implementation is macro-generated; changes affect all three watcher types at once.
- Queue reinsert semantics preserve active handles across callbacks, so callback code that stops/closes handles must remain compatible with the move-and-run iteration pattern.
- `start` silently succeeds when already active, which callers may rely on for idempotence.

## Test/build signals
- Build signal is straightforward because one macro generates all variants.
- Tests should verify start/stop idempotence, callback execution order, mutation during callbacks, and close behavior for `prepare`, `check`, and `idle`.
