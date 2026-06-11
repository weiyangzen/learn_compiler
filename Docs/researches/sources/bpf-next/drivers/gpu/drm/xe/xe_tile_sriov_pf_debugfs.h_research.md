# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_tile_sriov_pf_debugfs.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_tile_sriov_pf_debugfs.h`
- Purpose: Public entrypoint for per-tile SR-IOV PF debugfs population.
- Important symbols/config: Declares `xe_tile_sriov_pf_debugfs_populate(tile, parent, vfid)`.
- Dependencies/integration/risk/study: Called by higher-level SR-IOV PF debugfs tree builders. Read with the `.c` file for dentry-private assumptions.
