# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_sysfs.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_sysfs.h`
- Purpose: PF SR-IOV sysfs setup API.
- Important symbols/config: Declares `xe_sriov_pf_sysfs_init()`, `xe_sriov_pf_sysfs_link_vfs()`, and `xe_sriov_pf_sysfs_unlink_vfs()`.
- Dependencies/integration/risk/study: Used by PF bring-up and VF enable/disable flows. Read with `xe_sriov_pf_sysfs.c` to see when the tree is created versus when VF PCI-device symlinks appear.
