# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_log_debugfs.h

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_log_debugfs.h`
- Purpose: declaration-only header for registering GuC log debugfs files.
- Important symbols: `intel_guc_log_debugfs_register(struct intel_guc_log *log, struct dentry *root)`.
- Integration/study notes: keeps debugfs exposure separate from core log transport logic.
