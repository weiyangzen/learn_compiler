# Research: sources/bpf-next/kernel/unwind/deferred.c

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/unwind/deferred.c`
- Purpose: deferred user-space stack unwinding infrastructure, allowing non-faultable or NMI callers to request a user stack trace that is later produced in a safe task-work context.
- Important symbols: `unwind_deferred_request()` queues per-task work and returns a context cookie; `unwind_user_faultable()` populates/caches the trace; `process_unwind_deferred()` dispatches callbacks; `unwind_deferred_init()`/`cancel()` manage callback slots.
- Dependencies/config: relies on task work, per-task `unwind_info`, optional `CONFIG_ARCH_HAVE_NMI_SAFE_CMPXCHG`, `DEFINE_STATIC_SRCU(unwind_srcu)`, and the lower-level `unwind_user()` implementation.
- Integration role: bridges tracing/profiling contexts that cannot fault against later safe execution points, with callback multiplexing via bits in `unwind_mask`.
- Risks: bit allocation is globally finite (`unsigned long` minus reserved bits); cancellation clears bits across all threads and depends on SRCU grace periods; cookie generation assumes stable per-entry semantics and disabled interrupts.
- Study notes: key model is “request now, unwind at kernel exit, cache within one user→kernel entry context.” `UNWIND_PENDING` and `UNWIND_USED` distinguish queued work from cached-trace reuse.
