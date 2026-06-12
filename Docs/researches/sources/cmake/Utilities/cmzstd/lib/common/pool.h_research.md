# Research: sources/cmake/Utilities/cmzstd/lib/common/pool.h

## Purpose
`pool.h` declares the internal thread-pool interface used by multithreaded zstd components. It exposes creation, destruction, resizing, queueing, and synchronization operations while keeping the pool context opaque.

## Important APIs/data structures
- Opaque handle: `typedef struct POOL_ctx_s POOL_ctx;`.
- Constructors: `POOL_create()` and `POOL_create_advanced()`.
- Lifecycle and synchronization: `POOL_free()`, `POOL_joinJobs()`, `POOL_resize()`, and `POOL_sizeof()`.
- Job submission: `POOL_add()` and `POOL_tryAdd()`.
- Callback type: `typedef void (*POOL_function)(void*);`.
- The advanced constructor depends on `ZSTD_customMem`, exposed by including `../zstd.h` under `ZSTD_STATIC_LINKING_ONLY`.

## Control flow
- This header itself has no executable logic, but its API describes the intended lifecycle:
  - Create a pool with a fixed queue bound and at least one worker slot.
  - Submit jobs asynchronously through `POOL_add()` or opportunistically through `POOL_tryAdd()`.
  - Optionally resize the worker count while preserving the queue.
  - Wait for all queued work with `POOL_joinJobs()`.
  - Free the pool with `POOL_free()`.
- The documentation also establishes a critical caller-side ownership rule: the `opaque` argument supplied to `POOL_add()` must remain valid until the asynchronous callback has finished.

## Dependencies
- `zstd_deps.h` provides common base types.
- `../zstd.h` is included in static-linking mode to expose `ZSTD_customMem`, which is part of the advanced constructor contract.

## Integration points
- `pool.c` is the sole implementation of this contract in the listed subset.
- Higher-level multithreaded zstd code can choose the simple constructor or thread custom allocators into `POOL_create_advanced()`.
- The API is intentionally generic, so any internal subsystem that can express work as `POOL_function(void*)` can schedule onto the same pool implementation.

## Risks
- Because `POOL_ctx` is opaque, correctness depends entirely on callers respecting documented lifetime and blocking semantics.
- `POOL_add()` may block when the queue is full; integration code that assumes non-blocking behavior can deadlock under load.
- `POOL_tryAdd()` returns only a boolean success/failure signal, so callers need their own fallback path or retry policy.
- `POOL_resize()` changes only thread count, not queue capacity; misuse could leave a subsystem under-provisioned while appearing “resized.”

## Test/build signals
- The API comments encode the primary behavioral contracts, especially blocking vs non-blocking enqueue and `numThreads >= 1`.
- `POOL_sizeof(NULL) == 0` is a documented edge case.
- Since this header feeds both threaded and non-threaded implementations in `pool.c`, contract tests should be run in both configurations.
