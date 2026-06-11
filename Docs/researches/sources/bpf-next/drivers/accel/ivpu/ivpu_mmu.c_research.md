# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_mmu.c

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_mmu.c`
- Purpose: programs the IVPU SMMU/MMU registers, owns command/event queue memory, installs stream/context tables, invalidates TLBs, and handles MMU fault/error interrupts.
- Important symbols: large register/mask set defines the hardware contract; `ivpu_mmu_reset()` brings queues/registers online; `ivpu_mmu_cmdq_sync()` submits MMU commands and waits for consumer progress; `ivpu_mmu_cdtab_entry_set()` updates context descriptors; `ivpu_mmu_irq_evtq_handler()` translates MMU events into per-context fault state and abort work.
- Dependencies: direct register IO macros (`REGV_*`, `REG_SET_FLD`, `REG_GET_FLD`), context table structs from `ivpu_mmu.h`, per-context state via `context_xa`, and PM recovery on unrecoverable global/reserved-context faults.
- Integration role: hardware translation backbone for BO mapping and fault containment; job recovery paths depend on its ability to disable further SSID events and discard queued faults.
- Risks: correctness depends on explicit cache flushes when snooping is disabled; event/command queue producer-consumer wrap logic is hardware-specific; `ivpu_mmu_cdtab_entry_set()` rejects only `ssid > COUNT`, so boundary use deserves scrutiny; some helper calls in fault-disabling path ignore return values.
- Study notes: stream table only links stream IDs 0 and 3; global/reserved contexts are intentionally configured to turn faults into visible device events; MMU “on” state gates invalidations and descriptor reconfiguration.
