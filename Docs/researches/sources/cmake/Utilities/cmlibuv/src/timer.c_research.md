# Research: sources/cmake/Utilities/cmlibuv/src/timer.c

## Purpose
This file implements `uv_timer_t` on top of the intrusive heap from `heap-inl.h`. It owns timer ordering, repeat scheduling, timeout computation, and dispatch of expired timers in the event loop.

## Important APIs/Data Structures
- Public APIs: `uv_timer_init()`, `uv_timer_start()`, `uv_timer_stop()`, `uv_timer_again()`, `uv_timer_set_repeat()`, `uv_timer_get_repeat()`, and `uv_timer_get_due_in()`.
- Internal APIs: `uv__next_timeout()`, `uv__run_timers()`, and `uv__timer_close()`.
- `timer_heap()` abstracts the platform-specific storage location of the loop’s timer heap.
- `timer_less_than()` orders timers first by absolute timeout, then by `start_id` for deterministic tie-breaking.

## Control Flow
- `uv_timer_start()` stops any existing schedule, computes an absolute timeout relative to `loop->time`, clamps overflow to `UINT64_MAX`, stores repeat/start metadata, inserts the timer into the heap, and marks the handle active.
- `uv__next_timeout()` peeks at the heap minimum to tell the poll backend how long it can block.
- `uv__run_timers()` repeatedly pops all timers whose timeout is due, moves them to a ready queue, then iterates that queue calling `uv_timer_again()` before invoking each callback. This ensures repeating timers are rescheduled relative to the current loop time before user code runs.
- `uv_timer_stop()` removes an active timer from the heap or just detaches its queue node if it was already dequeued for ready processing.

## Dependencies
- Internal headers: `uv.h`, `uv-common.h`, and `heap-inl.h`.
- Queue primitives through the embedded `node.queue`.
- `limits.h` for `INT_MAX`.

## Integration Points
- `core.c` calls `uv__next_timeout()` to compute backend sleep time and `uv__run_timers()` as part of the main loop cycle.
- `fs-poll.c` uses `uv_timer_t` as its scheduling mechanism.
- The heap implementation from `heap-inl.h` is tightly coupled to the `uv_timer_t` embedded node layout.

## Risks
- Timer correctness depends on `loop->time` being updated consistently by the event loop; stale time leads to delayed or early execution.
- Repeating timers are rescheduled before callbacks fire, which is intentional but important for reentrancy assumptions.
- The dual use of `node` as either heap state or ready-queue node is efficient but subtle.

## Test/Build Signals
- The Windows branch stores the timer heap as a heap-allocated pointer while Unix embeds it in the loop, so both layouts must remain supported.
- Overflow handling and tie-breaking by `start_id` are explicit behavior worth preserving in tests.
