# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_debugfs.c

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_debugfs.c`
- Purpose: builds the PF/VF SR-IOV debugfs tree and exposes provisioning, policy, scheduler-group, runtime, control, and config-blob interfaces.
- Important symbols: `extract_gt()/extract_xe()/extract_vfid()` reconstruct context from dentries; macro-generated setters/getters create numeric debugfs attributes for policy/config/thresholds; `control_write()` maps `"stop"`, `"pause"`, `"resume"` to PF control APIs; `config_blob_*` serializes/deserializes VF config.
- Dependencies/integration: ties together PF config/policy/control/monitor/service modules and debugfs helpers; requires runtime PM guards before mutating HW-backed state; scheduler-group files depend on GuC policy support.
- Risks: many files are writable from debugfs, so validation quality matters; dentry parent walking is layout-dependent; `config_blob_write()` accepts raw user blobs up to 4 KiB and forwards them to restore logic; comments note a TODO where scheduler-group debugfs may be registered before policy init knows real group availability.
- Study notes: the debugfs tree comments are useful for understanding PF/VF hierarchy. The file also shows which PF capabilities are intended for operator control versus read-only inspection.
