# Research: sources/cargo/src/cargo/core/compiler/job_queue/mod.rs

## Purpose
This module is Cargo’s central build executor. It stores dependency-ordered jobs, schedules them subject to jobserver concurrency limits, receives events from workers, manages progress and diagnostic output, and finalizes build-wide reporting such as timings and future-incompatibility summaries.

## Important APIs and Data Structures
`JobQueue` is the public builder/executor around `DependencyQueue<Unit, Artifact, Job>`. `DrainState` is the live execution state used after queue finalization. Core types include `Artifact` for dependency edge granularity (`All` vs `Metadata`), `Message` for all worker-to-main-thread events, `JobId`, `WarningCount`, `FixableWarnings`, `ErrorsDuringDrain`, and `DiagDedupe`. The primary methods are `JobQueue::new`, `enqueue`, and `execute`, plus `DrainState::spawn_work_if_possible`, `handle_event`, `wait_for_events`, `drain_the_queue`, `run`, `finish`, `note_working_on`, and `report_warning_count`.

## Control Flow
Planning code first creates a `JobQueue`, then `enqueue` inserts units with dependency edges and a placeholder cost. `enqueue` also synthesizes transitive `Artifact::All` edges when a unit requires upstream object files beyond pipelined metadata. `execute` finalizes the dependency queue, initializes progress/timing state, starts helper threads for jobserver tokens and optional rustfix diagnostics, and enters `drain_the_queue`. Inside that loop, Cargo repeatedly dequeues ready work into a priority-sorted `pending_queue`, requests tokens early, spawns as many jobs as token rules allow, then blocks on incoming `Message`s. `handle_event` updates diagnostics, warnings, timing, future-incompat data, metadata completions, and job completion state. When everything drains successfully it emits final timings, an optional JSON `build-finished` message, a human-readable `Finished` status, and a persisted future-incompat report.

## Dependencies
The module depends on the `job` and `job_state` submodules, `BuildRunner` and unit-graph helpers, the `jobserver` crate for concurrency tokens, Cargo shell/progress/timing utilities, `DependencyQueue`, rustfix’s diagnostic server, `UnusedDepState`, and the `future_incompat` module for end-of-build reporting.

## Integration Points
This is the runtime hub for the compiler subsystem. It consumes `Job`s produced by fingerprinting and compilation planning, coordinates with `BuildRunner` for dependency metadata and lock management, prints through `GlobalContext::shell`, forwards diagnostics to rustfix, records timings, feeds future-incompatibility persistence, and emits machine-readable build completion JSON when requested.

## Risks
The module’s own docs call out unpolished scheduling and nontrivial deadlock concerns around bounded vs unbounded queue usage. Correctness depends on subtle invariants: active jobs must always send finish messages, tokens must be dropped when excess, and metadata/artifact edges must mirror actual compilation dependencies. Error handling intentionally avoids early returns so the event queue can keep draining; changes that reintroduce `?` in the main loop could strand worker threads or lose output.

## Test and Build Signals
There are no inline tests in this file. Observable signals include progress-bar updates, `Compiling`/`Checking`/`Fresh` status messages, timing reports, optional machine JSON `build-finished` output, warning summaries with `cargo fix` hints, and end-of-build future-incompatibility report persistence.
