# Research: sources/bpf-next/include/linux/percpu_counter.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/percpu_counter.h`
- Approximate counter API that combines a global count with per-CPU deltas for scalable updates.
- Important symbols are `struct percpu_counter`, `percpu_counter_batch`, init/destroy functions, `percpu_counter_add_batch()`, `percpu_counter_sum()`, `percpu_counter_compare()`, limited-add helpers, and the UP fallback implementation.
- Dependencies are spinlocks, lists/hotplug support, and percpu allocation.
- Integration role: suited for high-frequency counters where exact reads are rare and bounded inaccuracy is acceptable, such as filesystem/accounting paths.
- Risks and study notes: `percpu_counter_read()` is intentionally approximate and may even be slightly negative for counters that conceptually should not be. Use `sum()` or `sum_positive()` when exactness matters, and initialize before first use.
