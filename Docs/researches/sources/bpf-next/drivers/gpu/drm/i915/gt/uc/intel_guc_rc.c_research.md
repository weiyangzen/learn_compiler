# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_rc.c

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_rc.c`
- Purpose: implements GuC RC ownership toggling, deciding whether firmware or host controls RC-related behavior.
- Important symbols: support/selection predicates, `guc_action_control_gucrc()`, shared helper `__guc_rc_control()`, and public `intel_guc_rc_enable()/disable()`.
- Dependencies/integration: tied to GuC submission readiness and Gen12+ support; issues `INTEL_GUC_ACTION_SETUP_PC_GUCRC` through normal GuC send path and logs mode changes.
- Risks/study notes: very small control surface; failure paths are mostly transport/feature gating, so this file is mainly a policy wrapper around a single firmware action.
