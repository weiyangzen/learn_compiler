# Research: sources/bpf-next/arch/x86/kernel/apic/vector.c

Source group: `group-000922-b97fc59e5477`
Grouped report: `Docs/researches/groups/group-000922-b97fc59e5477_research.md`

## `sources/bpf-next/arch/x86/kernel/apic/vector.c`
- Purpose: local-APIC vector allocator and top-level x86 vector IRQ domain, including vector assignment, migration, reservation, cleanup, debug output, and legacy-vector bookkeeping.
- Important symbols:
  `struct apic_chip_data` holds `irq_cfg`, current/previous vector+CPU, move state, managed/reserved flags;
  global `x86_vector_domain`, `vector_lock`, `vector_matrix`, `vector_searchmask`;
  core helpers `assign_irq_vector*()`, `x86_vector_alloc_irqs()`, `x86_vector_activate()/deactivate()`, `irq_complete_move()`, `vector_schedule_cleanup()`.
- Dependencies: IRQ matrix allocator, per-CPU `vector_irq[]`, APIC destination calculator, IO-APIC and MSI layers, CPU hotplug, tracepoints.
- Integration role: this is the central bridge from Linux IRQ descriptors to concrete LAPIC vectors/destination APIC IDs. IO-APIC, MSI, HPET, and remapping domains all ultimately depend on it.
- Risks/study notes: migration is intentionally multi-stage and deferred-cleanup based; stale old vectors are tracked with `prev_vector`/`move_in_progress`; hotplug paths (`apic_force_complete_move()`, cleanup timers, managed IRQ reservations) are the highest-complexity areas.
