# Research: sources/cargo/src/cargo/core/compiler/job_queue/job_state.rs

## Purpose
This file defines the per-job execution context passed into every `Job`. It is the communication bridge from worker code back to Cargo’s coordinator thread, covering process status, stdout/stderr, diagnostics, artifact milestones, future-incompat reports, timing events, and fine-grained locking.

## Important APIs and Data Structures
`JobState<'a, 'gctx>` holds the shared message queue, optional direct-output sink, the current `JobId`, a `Cell<bool>` tracking whether an rmeta completion message is still required, an `Arc<LockManager>`, and the active `WarningHandling` mode. Key methods are `running`, `stdout`, `stderr`, `emit_diag`, `warning`, `rmeta_produced`, `lock_exclusive`, `downgrade_to_shared`, `on_section_timing_emitted`, `future_incompat_report`, `unused_externs`, and the internal `run_to_finish`.

## Control Flow
`JobQueue::run` constructs a `JobState` for each started job. Worker code then uses the state methods to push `Message` values back to the queue or, for fresh jobs, to print immediately through `DiagDedupe` to avoid deadlock. `run_to_finish` wraps `job.run(&self)` in a `FinishOnDrop` guard so the coordinator always receives a terminal `Message::Finish`, even on panic. If a metadata artifact was expected but the job succeeded without calling `rmeta_produced`, `run_to_finish` synthesizes a metadata-finished message before the final `Artifact::All` completion.

## Dependencies
This module depends on the job-queue types `Message`, `Artifact`, `DiagDedupe`, `Job`, and `JobId`; on `LockManager`/`LockKey` for build-unit locking; on `FutureBreakageItem`, `SectionTiming`, and `InternedString` for specialized compiler events; and on `cargo_util::ProcessBuilder` plus the bounded/unbounded `Queue` abstraction for transport.

## Integration Points
Every executable job in Cargo receives this state. It is the only supported path for build workers to emit compiler diagnostics, warning counts, rustfix messages, future-incompatibility payloads, unused-extern information, and lock transitions back into `job_queue/mod.rs`.

## Risks
The file documents a real deadlock hazard: when `output` is `Some`, callers must avoid bounded queue writes for output-like messages because the same thread is also responsible for draining them. The rmeta bookkeeping is subtle and depends on worker code correctly calling `rmeta_produced` exactly once when needed. The direct-output path is constrained by the current single-threaded shell wrapper, so future shell synchronization changes would need careful review.

## Test and Build Signals
There are no inline tests here. Runtime signals include emitted `Message` traffic, synthetic metadata completion for fresh jobs, and panic-safe finalization via the `FinishOnDrop` behavior.
