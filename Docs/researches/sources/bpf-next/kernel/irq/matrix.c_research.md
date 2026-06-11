# Research: sources/bpf-next/kernel/irq/matrix.c

Source group: `group-003916-e4b4293ff535`
Grouped report: `Docs/researches/groups/group-003916-e4b4293ff535_research.md`

## `sources/bpf-next/kernel/irq/matrix.c`
- Purpose: CPU-local/global bitmap allocator for interrupt/vector slots, especially for architectures/controllers that need per-CPU vector accounting.
- Important symbols: `struct cpumap` and `struct irq_matrix`; allocation helpers `matrix_alloc_area()`, `matrix_find_best_cpu()`, `matrix_find_best_cpu_managed()`; public API `irq_matrix_alloc*()`, `irq_matrix_free()`, `irq_matrix_reserve*()`, `irq_matrix_online/offline()`.
- Configuration pivot: `CONFIG_GENERIC_IRQ_DEBUGFS` adds snapshot dumping via `irq_matrix_debug_show()`.
- Dependencies: percpu allocation, bitmap helpers, cpumasks, CPU online iteration, and tracepoints from `trace/events/irq_matrix.h`.
- Integration role: provides reusable accounting/allocation substrate for vector-managed IRQ backends; distinguishes regular, managed, and system-reserved slots.
- Risks: accounting is subtle across online/offline CPUs, managed vs non-managed allocations, and reserved-vs-real allocations; `irq_matrix_free()` only decrements `total_allocated` when CPU is online, which is deliberate but worth checking against caller expectations.
- Study notes: understand the three maps first: per-CPU `alloc_map`, per-CPU `managed_map`, and global `system_map`; then track how `available`, `managed_allocated`, `global_available`, and `global_reserved` move.
