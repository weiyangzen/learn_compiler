# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_vf.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_vf.h`
- Purpose: public VF-side SR-IOV API for bootstrap, config/runtime queries, migration handling, virtual register access, printing, and migration wait helpers.
- Important symbols: exported helpers mirror the major flows in `xe_gt_sriov_vf.c`.
- Dependencies/integration: consumed by VF initialization, debugfs, and register access paths.
- Risks/study notes: function set clearly separates bootstrap/connect/query/migration phases.
