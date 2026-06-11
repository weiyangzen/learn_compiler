# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_debugfs.c

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_debugfs.c`
- Purpose: registers GT-level debugfs nodes and implements reset/steering file behavior.
- Important symbols: `intel_gt_debugfs_reset_show/store()`, `steering_show()`, `intel_gt_debugfs_register()`, `intel_gt_debugfs_register_files()`.
- Dependencies/integration: hooks into GT error handling/reset path, MCR steering reporting, engine/PM/SSEU/uc debugfs registration, and DRM debugfs root.
- Risks/study notes: manual reset path waits for reset backoff clearance before injecting an error/reset; file creation is conditional via optional `eval` callbacks.
