# Research: sources/cargo/src/cargo/util/queue.rs

## Purpose
This module provides a simple thread-safe bounded/unbounded queue abstraction for producer/consumer coordination inside Cargo.

## Important APIs/Data Structures
- `Queue<T>` owns a `Mutex<State<T>>`, a popper `Condvar`, a bounded-capacity `Condvar`, and a numeric `bound`.
- Public operations are `new`, `push`, `push_bounded`, `pop`, and `try_pop_all`.

## Control Flow
- `push` appends unconditionally and wakes one blocked popper.
- `push_bounded` blocks on `bounded_cv` until the queue length drops below `bound`, then pushes and wakes a popper.
- `pop` waits up to the provided timeout for a non-empty queue, returns `None` on timeout, otherwise pops one item and wakes one bounded pusher if capacity became available.
- `try_pop_all` drains the entire queue immediately and wakes all bounded producers.

## Dependencies
- Uses only standard synchronization primitives and `VecDeque`.

## Integration Points
- Re-exported from `util/mod.rs`.
- Useful for worker-thread communication where standard channels are either too opinionated or need bounded backpressure plus timed pop behavior.

## Risks
- The design assumes threads cannot be canceled while waiting, as noted in comments around notifications.
- `bound` applies only to `push_bounded`; plain `push` can still grow without limit.

## Test/Build Signals
This file has no local tests. Its behavior is small and typical of mutex/condvar queue implementations.
