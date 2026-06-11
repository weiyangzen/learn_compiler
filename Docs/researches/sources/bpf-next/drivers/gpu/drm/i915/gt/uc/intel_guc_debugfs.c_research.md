# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_debugfs.c

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_debugfs.c`
- Purpose: registers GuC-oriented debugfs endpoints for status, registered contexts, SLPC info, and a pair of writable submission tuning knobs.
- Important symbols: `guc_info_show`, `guc_registered_contexts_show`, `guc_slpc_info_show`, and setters/getters for `sched_disable_delay_ms` and `sched_disable_gucid_threshold`.
- Dependencies/integration: fronts existing subsystems (`intel_guc_log`, CT, submission, ADS policy, SLPC) via `intel_gt_debugfs_register_files`; guarded by feature predicates like `intel_guc_is_supported()`, `intel_guc_submission_is_used()`, and `intel_guc_slpc_is_used()`.
- Risks/study notes: writable debugfs paths clamp values but otherwise directly mutate runtime submission state; this is operator-facing diagnostics/tuning code, not a stable userspace ABI.
