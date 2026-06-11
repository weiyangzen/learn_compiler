# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_debugfs.h

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_debugfs.h`
Purpose: single exported entry point for GuC debugfs registration. Important symbol: `xe_guc_debugfs_register(struct xe_guc *guc, struct dentry *parent)`. Dependencies/integration: lightweight forward declarations only. Risks/study notes: the header exposes only registration, so all per-file policy decisions remain internal to `xe_guc_debugfs.c`.
