# Research: sources/cmake/Source/cmWorkerPool.h

## Purpose
Declares a generic threaded job pool with optional external-process execution support and fence-job semantics.

## Important APIs/Data Structures
- `ProcessResultT` stores child-process exit status, terminating signal, stdout, stderr, and an error message.
- `JobT` is the abstract base class for queued jobs and exposes `Process`, `Pool`, `UserData`, `WorkerIndex`, and `RunProcess` to derived jobs.
- `JobFenceT` and `JobEndT` are built-in barrier/termination job types.
- `cmWorkerPool` exposes `SetThreadCount`, `Process`, `Abort`, `PushJob`, and `EmplaceJob`.

## Control Flow
The API separates queue construction from execution: jobs can be pushed before or during `Process`, while `Process` blocks until a job aborts the pool. `JobT::Work` is private and invoked by internals to attach pool context before dispatching derived `Process()` implementations.

## Dependencies
- `cm/memory` for `std::unique_ptr` helpers.
- Standard containers and integer types.
- Forward declaration of `cmWorkerPoolInternal`, which hides the implementation details.

## Integration Points
Any subsystem needing bounded parallelism can derive from `JobT`, store custom state, and optionally launch read-only child processes. `UserData` lets one caller-provided context object be shared across all jobs in a run.

## Risks
The contract that `Pool()`, `UserData()`, `WorkerIndex()`, and `RunProcess()` are valid only during `JobT::Process()` is important and easy to misuse. `Process()` runs until a job aborts the pool, so callers need to queue an explicit terminating condition such as `JobEndT`.

## Test/Build Signals
Header-level coverage is indirect through implementations of custom jobs. Tests should validate inheritance patterns, process result reporting, fence ordering, and safe shutdown through `Abort` or `JobEndT`.
