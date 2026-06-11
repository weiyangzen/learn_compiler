# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_topology.h

Source group: `group-001836-9112b0721518`
Grouped report: `Docs/researches/groups/group-001836-9112b0721518_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_topology.h`
- Public topology interface for GT fuse data, centered on initialization/dump and helpers that query DSS/L3 presence and layout.
- Important API pieces are `for_each_dss`, `xe_gt_topology_mask_last_dss()`, `xe_dss_mask_group_ffs()`, `xe_gt_topology_has_dss_in_quadrant()`, and `xe_gt_topology_report_l3()`.
- This header is a thin contract over bitmap-based topology state stored in `struct xe_gt`; study it together with `xe_gt_types.h` and the `for_each_dss_steering(...)` users.
