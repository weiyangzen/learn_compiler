# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_mmu.h

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_mmu.h`
- Purpose: shared MMU state definitions and exported MMU control/IRQ helpers.
- Important symbols: `struct ivpu_mmu_info` owns a mutex, CD/stream tables, cmd/event queues, and an `on` bit; exported APIs cover init/enable/disable, context descriptor updates, TLB invalidation, IRQ handling, and fault-event suppression.
- Dependencies: requires `struct ivpu_mmu_pgtable` from `ivpu_mmu_context.h` at call sites even though the header only forward-uses it in prototypes.
- Integration role: common state container embedded in `struct ivpu_device`.
- Risks: queue state is shared mutable hardware-facing memory, so callers must respect locking assumptions.
- Study notes: comments document the lock coverage precisely, useful when following multi-module fault/recovery flows.
