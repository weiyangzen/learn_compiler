# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm_debugfs.c

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm_debugfs.c`
- Purpose: debugfs views and control hooks for GT PM state, forcewake, RC6/RPS/frequency telemetry, LLC data, and perf-limit reasons.
- Important symbols: `intel_gt_pm_debugfs_forcewake_user_open/release()`, `fw_domains_show()`, `drpc_show()` with `vlv/gen6/ilk/mtl` backends, `intel_gt_pm_frequency_dump()`, `rps_boost_show()`, `perf_limit_reasons_*()`.
- Dependencies/integration: reads uncore/PCODE/IOSF-SB registers, uses RC6/RPS helpers, runtime PM, and GT perf-limit register selector from `intel_gt.c`.
- Risks/study notes: many files are conditional on generation or SLPC usage; `forcewake_user` directly influences PM state and uncore user forcewake accounting, so it is an invasive debug interface.
