# Research: sources/cargo/src/cargo/core/compiler/job_queue/job.rs

## Purpose
This file defines the smallest executable scheduling units used by Cargo’s job queue. It wraps closures as `Work`, combines them into `Job`s, and annotates each job with freshness so the queue can decide whether to run it inline or on a worker thread.

## Important APIs and Data Structures
`Work` is a boxed `FnOnce(&JobState) -> CargoResult<()>` with constructors `new` and `noop`, an execution method `call`, and composition via `then`. `Job` bundles a `Work` and a `Freshness`, and exposes `new_fresh`, `new_dirty`, `run`, `freshness`, `before`, and `after`. `Freshness` is a small enum with `Fresh` and `Dirty(DirtyReason)` plus convenience predicates.

## Control Flow
Higher-level compiler stages create `Job`s after planning a unit. `before` and `after` mutate an existing job by replacing the stored `Work` and chaining new closures around it. When the job queue executes a unit, it calls `Job::run`, which delegates to the wrapped closure. Freshness is inspected before execution so fresh jobs can run immediately on the coordinator thread while dirty jobs can pay the cost of threaded execution.

## Dependencies
This file depends on `JobState` for the execution context, `DirtyReason` for dirty jobs, and `CargoResult` for error propagation. Internally it uses `std::mem::replace` to swap closures while preserving composition order.

## Integration Points
`fingerprint/mod.rs` returns `Job::new_fresh` or `Job::new_dirty` depending on rebuild detection, and `job_queue/mod.rs` reads `Freshness` to decide scheduling and status reporting. The chaining helpers are used by compilation setup code that wants pre- and post-work hooks around a base unit action.

## Risks
`Work` is opaque and `Debug` intentionally hides internals, so diagnosing composition mistakes requires external tracing. Because `Work` is `FnOnce`, sequencing bugs are easy to introduce if callers assume reusability. The freshness label is advisory for scheduling behavior; if code incorrectly marks a job fresh, it can change concurrency and output semantics even if the closure still performs substantial work.

## Test and Build Signals
There are no inline tests in this file. The main runtime signal is indirect: the job queue’s behavior changes based on `Freshness`, and any misclassification shows up as different status messages, threading behavior, or missing dirty-reason output.
