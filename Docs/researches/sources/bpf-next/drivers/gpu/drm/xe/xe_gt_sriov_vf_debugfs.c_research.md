# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_vf_debugfs.c

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_vf_debugfs.c`
- Purpose: registers VF-specific GT debugfs entries under `gtX/vf`.
- Important symbols: `vf_info[]` exposes `self_config`, `abi_versions`, and optionally `runtime_regs`; in debug builds `resfix_stoppers` provides migration delay injection control.
- Dependencies/integration: reuses simple GT debugfs show wrapper with VF print functions from `xe_gt_sriov_vf.c`.
- Risks: `resfix_stoppers` is explicitly a testing hook that can stall migration recovery.
- Study notes: useful for observing negotiated ABI/runtime state without tracing MMIO or relay traffic.
