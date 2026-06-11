# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_log.h

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_log.h`
- Purpose: public state and API for GuC log management.
- Important symbols: log-level macros (`GUC_LOG_LEVEL_*`), section enum, `struct intel_guc_log`, relay operations, sizing helpers, and dump/info entry points.
- Integration/study notes: the struct makes the ownership model explicit: one combined VMA/WC map, a relay sub-structure with its own mutex/work item, and per-buffer overflow/flush stats keyed by `enum guc_log_buffer_type`.
