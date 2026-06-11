# Research: sources/bpf-next/include/linux/smp_types.h

Source group: `group-003812-1e35eff4f3e3`
Grouped report: `Docs/researches/groups/group-003812-1e35eff4f3e3_research.md`

## `sources/bpf-next/include/linux/smp_types.h`
- **Purpose:** Defines the low-level queued node type shared by SMP call-single queues and irq_work-style infrastructure.
- **Important symbols/configuration:** Flag/type bits (`CSD_FLAG_LOCK`, `IRQ_WORK_*`, `CSD_TYPE_*`, `CSD_FLAG_TYPE_MASK`) and `struct __call_single_node` with `llist` node plus unioned flag storage and optional 64-bit `src/dst`.
- **Dependencies:** `llist.h` and `atomic_t`.
- **Integration role:** Provides the compact tagged node layout that higher-level SMP/irq-work code interprets differently depending on the encoded `CSD_TYPE_*`.
- **Risks:** The comment makes clear that queue flushing reads `u_flags` with regular loads and relies on this exact tagged layout. This is a shared-memory layout contract, not a generic container type.
- **Study notes:** Read this together with `smp.h`’s `__call_single_data`; `__call_single_node` is the minimal transport envelope, while `__call_single_data` adds callback payload.
