# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_execlists.c

Source group: `group-001680-e8692a03f053`
Grouped report: `Docs/researches/groups/group-001680-e8692a03f053_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_execlists.c`
Purpose: extensive live selftest suite for execlists submission: context restore, preemption, timeslicing, request cancellation, virtual engines, semaphore chains, and reset behavior.

Important symbols/configuration:
- Submission/reset wait helpers: `wait_for_submit()`, `wait_for_reset()`, `engine_lock_reset_tasklet()`, `engine_unlock_reset_tasklet()`.
- Many focused live tests: `live_unlite_*`, `live_pin_rewind`, `live_hold_reset`, `live_error_interrupt`, `live_timeslice_*`, `live_preempt*`, `live_virtual_*`.
- Utility builders for tricky workloads: semaphore-chain emitters, rewinder requests, GPR-preservation batches, synthetic “gang” preemption chains, virtual-engine request generators.
- Uses priority manipulation via `i915_sched_attr` and direct scheduling callbacks.
- Exported suite: `intel_execlists_live_selftests()`; guarded to run only for `INTEL_SUBMISSION_ELSP`.

Dependencies:
- Pulls in engine heartbeat/reset, execlists internals, spinners, live-test helpers, GEM utilities, request/context APIs, timing helpers, and random/prime-number utilities.

Integration role:
- This is the deepest behavior testbed for legacy execlists submission. It probes correctness of rollback/lite-restore, preemption ordering, cancellation semantics, semaphore busywait preemption, virtual engine execution masks, and state preservation across sibling engines.

Risks:
- Extremely stateful and timing sensitive; many tests wedge the GT on failure by design.
- Heavy use of internal engine/execlists fields means these tests track implementation details closely; refactors can break tests even if user-facing behavior is unchanged.
- Several tests deliberately disable heartbeat or manipulate timeslice/preempt timeout properties; cleanup discipline is critical.
- Complexity is high enough that failures may be secondary effects rather than root-cause-local.

Study notes:
- Best file here for understanding execlists scheduling rules.
- `live_preempt_user()` and `preserved_virtual_engine()` are especially valuable: they verify that preemption resumes from the correct point and that per-context register state follows virtual-engine migration.
- `live_virtual_*` tests show how virtual engines layer over physical siblings while still participating in timeslicing, masks, reset, and state save/restore.
