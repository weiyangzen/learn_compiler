# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_debugfs.h

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_debugfs.h`
- Purpose: declaration-only header for registering GuC debugfs files.
- Important symbols: `intel_guc_debugfs_register(struct intel_guc *guc, struct dentry *root)`.
- Integration/study notes: all feature-specific debugfs details remain private to the `.c` file.
