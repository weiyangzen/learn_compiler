# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_migration.c

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_migration.c`
- Purpose: PF device-level migration stream manager for VF save/restore.
- Important symbols: per-VF migration state lookup, feature support/disable logic, init/cleanup, blocking save consumer, restore producer, raw read/write streaming, and aggregate migration size query.
- Dependencies/integration: coordinates PF packet protocol with GT-level migration/control endpoints and per-VF waitqueues/mutexes.
- Risks: concurrency and streaming state are delicate. Save side may block waiting for GT data; restore side special-cases descriptor/trailer and validates tile/GT routing. Feature can be disabled globally if prerequisites like memory IRQ are absent.
- Study notes: read with `xe_sriov_packet.c`; together they define the PF-side migration transport.
