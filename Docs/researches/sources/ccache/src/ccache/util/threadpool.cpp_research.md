# Research: sources/ccache/src/ccache/util/threadpool.cpp
## Purpose
`threadpool.cpp` implements the actual worker scheduling, queue coordination, shutdown behavior, and exception containment for the util thread pool.

## Important APIs/Data Structures
Key implementation pieces are the thread-local `t_current_pool`, `execute_task`, `enqueue_detach`, `shut_down`, and `worker_thread_main`. The thread-local marker is the most notable data structure because it enables safe re-entrant enqueue decisions.

## Control Flow
The constructor spawns at least one worker thread. `enqueue_detach` locks the queue, refuses work if shutting down, and when called from one of the pool’s own workers with a full queue, executes inline to avoid deadlock. Otherwise it waits for queue capacity, enqueues, and notifies a worker. `worker_thread_main` waits for tasks, pops one, notifies producers that space is available, and executes the task through `execute_task`, which swallows and logs exceptions. `shut_down` flips the stop flag, wakes all waiters, and joins every worker.

## Dependencies
It depends on `logging.hpp` for exception diagnostics and on standard concurrency/algorithm support.

## Integration Points
This module is a generic parallel workhorse for ccache subsystems that can benefit from bounded concurrency. Exception logging ties it into the global logging backend.

## Risks
Tasks that depend on strict failure propagation may be surprised because exceptions are logged and suppressed. The inline-execution fallback avoids deadlock but changes execution context and timing.

## Test/Build Signals
Important runtime signals include re-entrant enqueue under a full queue, idempotent shutdown, and future tasks completing despite internal exception swallowing.
