# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_vfio.c

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_vfio.c`
- Purpose: Exported bridge between Xe PF internals and the `xe-vfio-pci` module for VF migration/save/restore orchestration.
- Important symbols/config: `xe_sriov_vfio_get_pf()`, `xe_sriov_vfio_migration_supported()`, macro-generated wrappers for FLR prep/wait, pause/resume, save/restore triggers, error stop, and migration size/read/write operations.
- Dependencies/integration/risk/study: Wraps PF control and PF migration helpers, validates PF mode and `1..num_vfs`, and uses `xe_pm_runtime_noresume` guards. Study this with the VF restore docs in `xe_sriov_vf.c`; it is the exported ABI surface other modules actually call.
