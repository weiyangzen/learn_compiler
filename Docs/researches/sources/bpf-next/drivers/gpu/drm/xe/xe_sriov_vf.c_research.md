# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_vf.c

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_vf.c`
- Purpose: VF-side SR-IOV top-level init and migration capability gating, plus VF debugfs registration.
- Important symbols/config: `xe_sriov_vf_migration_supported()`, `xe_sriov_vf_migration_disable()`, early gate on memory-based IRQ support, late gate on GuC ABI `>= 1.27.0`, and `xe_sriov_vf_debugfs_register()` exposing `sa_info_vf_ccs`.
- Dependencies/integration/risk/study: Integrates with `xe_gt_sriov_vf_guc_versions()`, CCS migration support, and VF runtime flags in `xe->sriov.vf.migration`. The long doc block is worth studying: it explains PF/VF/GuC restore sequencing and the RESFIX handshake that motivates the CCS and migration state machinery.
