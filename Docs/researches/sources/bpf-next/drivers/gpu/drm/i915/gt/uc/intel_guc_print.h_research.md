# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_print.h

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_print.h`
- Purpose: standardizes GuC-prefixed logging by wrapping GT-scoped print and warning helpers.
- Important symbols: `guc_err/warn/notice/info/dbg`, rate-limited variants, probe-error wrapper, and `guc_WARN*` macros.
- Dependencies/integration: depends on `guc_to_gt()` and GT print helpers; this is the logging façade used across all GuC subsystems in this subset.
- Risks/study notes: purely macro-based, so call-site context and side effects matter; the wrappers keep GuC logs consistent without owning any state.
