# Research: sources/bpf-next/lib/percpu_counter.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/percpu_counter.c`
Purpose: fast batched per-CPU counters with a global exact count and hotplug support.
Important symbols: `percpu_counter_set`, `percpu_counter_add_batch`, `percpu_counter_sync`, `__percpu_counter_sum`, `__percpu_counter_compare`, `__percpu_counter_limited_add`, and bulk init/destroy via `__percpu_counter_init_many` / `percpu_counter_destroy_many`; global `percpu_counter_batch` is recomputed from online CPU count.
Dependencies: per-CPU memory, raw spinlocks, CPU hotplug states, optional debugobjects, and `cpu_online_mask | cpu_dying_mask` iteration.
Integration role: widely reusable approximate counter primitive for subsystems where exact atomic updates are too expensive.
Risks: read-vs-sum accuracy depends on batch size; correctness around interrupts differs by `CONFIG_HAVE_CMPXCHG_LOCAL`; users must destroy initialized counters and not access after teardown.
Study notes: two invariants matter: fast path updates only local deltas until threshold, and slow path folds them into `fbc->count`; hotplug dead callback flushes offline CPU deltas back into the global count.
