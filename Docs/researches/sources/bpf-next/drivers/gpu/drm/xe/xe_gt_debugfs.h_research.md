# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_debugfs.h

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_debugfs.h`
Purpose: declarations for GT debugfs registration and common DRM-info callbacks. Important symbols: `xe_gt_debugfs_register()`, `xe_gt_debugfs_simple_show()`, `xe_gt_debugfs_show_with_rpm()`. Dependencies/integration: shared by GT-specific debugfs producers. Risks/study: callback contracts rely on `drm_info_node` layout assumptions documented in `xe_gt_debugfs.c`.
