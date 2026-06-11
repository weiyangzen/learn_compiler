# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_tile_types.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_tile_types.h`
- Purpose: Master tile state definition covering MMIO, GT pointers, memory resources, SR-IOV per-tile state, PCODE, migration, sysfs/debugfs, and MERT.
- Important symbols/config: `struct xe_tile` contains root backpointer, IDs, `primary_gt`/`media_gt`, `mmio`, GGTT/VRAM/SA pools, SR-IOV PF LMTT vs VF self-config/balloons union, memirq, migrate pointer, and per-tile sysfs/debugfs handles. `tile_to_xe()` is a `_Generic` helper.
- Dependencies/integration/risk/study: This is the data hub for all tile-facing code in this subset. Study the SR-IOV union carefully: PF and VF tile state are mutually exclusive and code assumes the correct branch based on mode.
