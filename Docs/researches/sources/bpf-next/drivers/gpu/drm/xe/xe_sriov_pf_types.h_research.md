# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_types.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_types.h`
- Purpose: Central PF-side SR-IOV runtime state layout.
- Important symbols/config: `struct xe_sriov_metadata` stores per-VF `kobj`, negotiated service `version`, and migration state; `struct xe_device_pf` stores admin flags, VF count limits, `master_lock`, provisioning/migration/service state, sysfs root, and the `vfs` metadata array.
- Dependencies/integration/risk/study: This is the glue structure shared by PF provisioning, service ABI, migration, and sysfs/debugfs code. Risk/study focus is ownership and locking: `master_lock` is documented as protecting VF configs across GTs, but not every accessor in this subset uses it.
