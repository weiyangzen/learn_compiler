# Research: sources/ccache/unittest/test_util_threadpool.cpp

## Purpose
This file is the main concurrency suite for `util::ThreadPool`. It validates detached-task execution, bounded queue behavior, inline execution when workers re-enqueue into full queues, shutdown semantics, exception isolation, FIFO ordering on a single worker, and future-returning `enqueue` overloads.

## Important APIs/data structures
- `util::ThreadPool(thread_count, max_queue_size)`.
- `enqueue_detach`, `enqueue`, and `shut_down`.
- `std::future` results from `enqueue`.
- Extensive use of `std::atomic`, `std::condition_variable`, `std::mutex`, and `std::thread` to coordinate deterministic concurrency scenarios.

## Control flow
The suite progresses from basic execution counts to queue-capacity tests where extra producers must block until space is available. It then verifies that worker threads can safely enqueue further tasks even when the queue is full by executing inline instead of deadlocking. Shutdown tests ensure pending work completes, repeated shutdowns are safe, the destructor shuts down automatically, and post-shutdown enqueues are ignored. Exception tests confirm thrown tasks do not kill the pool. The later cases check concurrent producers, FIFO ordering with one worker, and many `enqueue` future scenarios including argument passing, void returns, exceptions, ready-state blocking, parallel computations, and shutdown before `future.get()`.

## Dependencies
The file depends on `ccache/util/threadpool.hpp`, doctest, and standard concurrency primitives.

## Integration points
ThreadPool is a reusable execution primitive for parallel cache operations or maintenance work. The queue-limit and inline-execution behavior show that the implementation is designed to avoid self-deadlock under nested scheduling.

## Risks
Concurrency tests are inherently timing-sensitive, though this suite tries to avoid sleeps by using condition variables. Even so, scheduler differences can expose flakiness. Any change in queue policy, shutdown semantics, or exception handling will likely require deliberate test updates.

## Test/build signals
`util::ThreadPool` is one of the strongest behavioral signals in the subset for concurrency correctness and API stability.
