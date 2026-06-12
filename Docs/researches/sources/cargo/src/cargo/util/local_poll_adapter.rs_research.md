# Research: sources/cargo/src/cargo/util/local_poll_adapter.rs

## Purpose
This module adapts an async, non-`Send` computation into a poll/wait interface suitable for synchronous control flow while caching successful results per key.

## Important APIs/Data Structures
- `LocalPollAdapter<'a, S, K, R>` holds a `FuturesUnordered<LocalBoxFuture<...>>`, a `HashMap<K, Poll<R>>` cache, and a cloneable `self_parameter`.
- `poll` schedules or retrieves work for one key.
- `wait` drains pending futures by running `crate::util::block_on_stream`.
- `pending_count` exposes in-flight work volume.

## Control Flow
- `poll` first checks the cache.
- Ready successes are cloned and returned from cache.
- Ready errors are returned once and removed, so failures are not cached permanently.
- Missing keys cause a future to be built; if it completes synchronously via `now_or_never`, the result is returned immediately and success is cached.
- Otherwise a `Poll::Pending` marker is inserted and the future is queued; `wait` later executes all pending futures and replaces those cache entries with `Poll::Ready`.

## Dependencies
- Uses `futures` local boxed futures and `FuturesUnordered`.
- Depends on `crate::util::block_on_stream`, re-exported from `util/mod.rs`.

## Integration Points
- Re-exported as `LocalPollAdapter` from `util/mod.rs`.
- Useful for single-threaded or !Send Cargo subsystems that need deduplicated async work without making the entire caller async.

## Risks
- Successful results must be cheap to clone; the API assumes that.
- Errors are retried on every subsequent poll because they are intentionally not cached.
- The adapter is local-only and not `Send`, so it does not generalize to multithreaded async execution.

## Test/Build Signals
This file includes local tests for immediate success/error, deferred success/error, and the "success cached, error retried" policy.
