# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_engines_debugfs.c

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_engines_debugfs.c`
- Purpose: debugfs exposure of per-engine dumps under each GT.
- Important symbols: `engines_show()`, `intel_gt_engines_debugfs_register()`.
- Dependencies/integration: iterates engines via `for_each_engine` and calls `intel_engine_dump()`.
- Risks/study notes: output quality depends entirely on engine dump implementation elsewhere.
