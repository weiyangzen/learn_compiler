# Research: sources/bpf-next/kernel/irq/migration.c

Source group: `group-003916-e4b4293ff535`
Grouped report: `Docs/researches/groups/group-003916-e4b4293ff535_research.md`

## `sources/bpf-next/kernel/irq/migration.c`
- Purpose: helpers for completing or cleaning up pending IRQ affinity moves, especially around CPU hotplug and masked-interrupt migration.
- Important symbols: `irq_fixup_move_pending()`, `irq_force_complete_move()`, `irq_move_masked_irq()`, `__irq_move_irq()`, `irq_can_move_in_process_context()`.
- Dependencies: irq descriptor/data/chip accessors, pending affinity masks on `irq_desc`, `irq_do_set_affinity()`, hierarchy parent traversal.
- Integration role: this is the bridge between affinity-setting logic in `manage.c` and actual deferred move completion in interrupt flow/hotplug contexts.
- Risks: assumes caller masking/locking discipline (`assert_raw_spin_locked(&desc->lock)` in `irq_move_masked_irq()`); `pending_mask` must remain consistent across hotplug; top-level `irq_data` normalization is relied on to avoid partial hierarchy moves.
- Study notes: pair this file with `irq_set_affinity_locked()` in `manage.c`; the “move pending” bit is the key shared state.
