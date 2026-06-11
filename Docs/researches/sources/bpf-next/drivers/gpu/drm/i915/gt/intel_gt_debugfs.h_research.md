# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_debugfs.h

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_debugfs.h`
- Purpose: debugfs support header with helper macros for seq-file based GT attributes.
- Important symbols: `DEFINE_INTEL_GT_DEBUGFS_ATTRIBUTE`, `DEFINE_INTEL_GT_DEBUGFS_ATTRIBUTE_WITH_SIZE`, `struct intel_gt_debugfs_file`.
- Dependencies/integration: simplifies GT-specific debugfs code across PM, engines, and steering views.
- Risks/study notes: macros hardwire `single_open`/`single_release` patterns; upper layers reuse reset helpers directly.
