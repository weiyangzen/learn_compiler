# Research: sources/bpf-next/kernel/trace/ring_buffer.c

Source group: `group-003944-749dc40fd0b8`
Grouped report: `Docs/researches/groups/group-003944-749dc40fd0b8_research.md`

## `sources/bpf-next/kernel/trace/ring_buffer.c`
- Purpose: main tracing ring buffer implementation for the kernel, covering per-CPU producer/consumer buffers, iterator reads, resizing, mmap/range/remote backends, overwrite mode, and self-test hooks.
- Core data structures: `trace_buffer` is the top-level buffer object; `ring_buffer_per_cpu` holds per-CPU state; `buffer_page` wraps a sub-buffer page plus list linkage and counters; `ring_buffer_meta`/`ring_buffer_cpu_meta` describe persistent mapped/range metadata; `ring_buffer_iter` supports non-consuming reads.
- Event encoding: events use compact headers with `type_len`, `time_delta`, and optional `TIME_EXTEND`/`TIME_STAMP` records. Helpers like `rb_event_length()`, `ring_buffer_event_length()`, `ring_buffer_event_data()`, and `ring_buffer_event_time_stamp()` decode size and timestamp semantics.
- Write path: `ring_buffer_lock_reserve()` disables preemption, blocks recursion via `trace_recursive_lock()`, and reserves space through `rb_reserve_next_event()`. `__rb_reserve_next()` manages timestamps, nested writers, page rollover, overwrite/drop policy, and padding. Commit/discard paths are `ring_buffer_unlock_commit()` and `ring_buffer_discard_commit()`.
- Read path: `ring_buffer_peek()` / `ring_buffer_consume()` perform consuming reads with reader-page swapping; `ring_buffer_read_start()` / iterator helpers provide non-consuming traversal; `ring_buffer_read_page()` supports page-granular extraction and annotates missed events with `RB_MISSED_*` flags.
- Memory/layout variants: `alloc_buffer()` supports normal allocation, preallocated address ranges (`__ring_buffer_alloc_range()` with persistent boot metadata), and remote read-only buffers (`__ring_buffer_alloc_remote()`). `ring_buffer_map()` / `ring_buffer_unmap()` expose user mappings via a meta page and stable sub-buffer IDs.
- Control/maintenance: APIs include resize (`ring_buffer_resize()`), sub-buffer order change, reset, enable/disable recording globally or per CPU, overwrite mode toggling, wakeup/poll support, CPU hotplug preparation, and stats queries (`entries`, `overruns`, bytes, oldest timestamp, etc.).
- Concurrency model: heavily relies on per-CPU ownership, preemption disabling, raw spinlocks for readers, atomic/local counters, cmpxchg-tagged list pointers for head-page movement, RCU synchronization during reset/disable, and irq_work wakeups for waiters.
- Dependencies: tracing clocks, sched/isolation helpers, irq_work, cpuhp, VM/mmap support, cache flush helpers, remote trace descriptors, and many architecture-specific atomics/spin primitives.
- Risks/study notes: this file is highly stateful and lockless in hot paths; the hardest areas are page-head flag protocol (`RB_PAGE_*`), timestamp recovery during nested interrupts, reader-page swaps racing writers, and resize/mmap/remote special cases. The startup self-test under `CONFIG_RING_BUFFER_STARTUP_TEST` is useful for understanding invariants and expected accounting.
