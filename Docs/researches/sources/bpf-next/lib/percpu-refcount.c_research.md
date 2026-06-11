# Research: sources/bpf-next/lib/percpu-refcount.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/percpu-refcount.c`
Purpose: scalable reference counting that starts in per-CPU mode and can switch to atomic mode for shutdown/zero detection.
Important symbols: `PERCPU_COUNT_BIAS` prevents premature zero during mode transitions; `percpu_ref_init/exit` allocate per-CPU counters and `struct percpu_ref_data`; switching logic is centered in `__percpu_ref_switch_mode()`, `__percpu_ref_switch_to_atomic()`, `percpu_ref_switch_to_atomic[_sync]()`, and `percpu_ref_switch_to_percpu()`; lifecycle helpers include `percpu_ref_kill_and_confirm()`, `percpu_ref_is_zero()`, `percpu_ref_reinit()`, and `percpu_ref_resurrect()`.
Dependencies: per-CPU allocation, RCU callbacks, global spinlock/waitqueue serialization, and public inline fast paths from `linux/percpu-refcount.h`.
Integration role: used where refcount hot paths need per-CPU scalability but teardown still needs a reliable final release callback.
Risks: kill/switch/reinit are subtle and partially blocking; callers must respect rules around dropping the initial ref before zero is possible; release/confirm callbacks must not sleep; misuse can underflow counts and trigger diagnostics.
Study notes: the core idea is “fast per-CPU increments until shutdown”; read `percpu_ref_switch_to_atomic_rcu()` closely because it explains the ordering and bias arithmetic.
