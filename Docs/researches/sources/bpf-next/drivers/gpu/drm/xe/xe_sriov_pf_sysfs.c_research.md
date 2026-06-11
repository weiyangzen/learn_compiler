# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_sysfs.c

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_sysfs.c`
- Purpose: Builds the PF-managed SR-IOV sysfs tree under `.../sriov_admin/`, exposing bulk profile knobs, per-PF/VF profile knobs, and VF control actions like `stop`.
- Important symbols/config: Custom `kobject` wrapper `xe_sriov_kobj`; macro-generated attribute handlers for bulk and per-VF provisioning; visibility filters hide VRAM nodes when LMTT/dGFX support is absent and restrict scheduler-priority writes mostly to PF. Store paths are guarded by runtime PM and `xe_sriov_pf_wait_ready(xe)`.
- Dependencies/integration/risk/study: Integrates directly with provisioning APIs, PF control helpers, PCI SR-IOV VF device lookup/linking, and PF metadata `vfs[n].kobj`. Risks: sysfs writes can trigger partial multi-GT provisioning failures; VF `device` symlink management is split between init/link/unlink paths and not fully devm-managed for enabled VFs, so lifecycle ordering matters.
