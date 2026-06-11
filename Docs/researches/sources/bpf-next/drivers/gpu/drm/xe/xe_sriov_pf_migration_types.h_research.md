# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_migration_types.h

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_migration_types.h`
- Purpose: PF migration state structures.
- Important symbols: device-level `struct xe_sriov_pf_migration` and per-VF `struct xe_sriov_migration_state` with waitqueue, mutex, pending packet, trailer, and descriptor.
- Integration role: backing state for the PF migration control/data path.
- Study notes: state is intentionally minimal; most protocol behavior lives in `xe_sriov_pf_migration.c` and `xe_sriov_packet.c`.
