# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_debugfs.c

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_debugfs.c`
Purpose: assembles per-GT debugfs surface, including info dumps, stats, and manual reset triggers. Important symbols/config: `xe_gt_debugfs_simple_show()`, `xe_gt_debugfs_show_with_rpm()`, `vf_safe_debugfs_list[]`, `pf_only_debugfs_list[]`, `stats`/`force_reset`/`force_reset_sync` file ops, and `xe_gt_debugfs_register()`. Dependencies/integration: ties GT-private data to debugfs dentries, uses runtime PM for safe MMIO access, and fans out to topology, MOCS, PAT, uC, SR-IOV, LRC, WA, and tuning dump functions. Risks/study: debugfs can trigger real asynchronous/synchronous GT resets, VF vs PF filtering matters for privileged state exposure, and several callbacks assume parent dentry private-data wiring.
