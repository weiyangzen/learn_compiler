# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbc_regs.h

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbc_regs.h`
Register map and bitfield definitions for legacy FBC, DPFC/ILK+ FBC, dirty-rect programming, debug status, stride override, and system-cache usage. Important configuration points: `FBC_CONTROL`, `DPFC_CONTROL`, `GLK_FBC_STRIDE`, `XE3_FBC_DIRTY_*`, `SNB_DPFC_*`, `MSG_FBC_REND_STATE`, `XE3P_LPD_FBC_SYS_CACHE_USAGE_CFG`. Risk/study note: several bit meanings are generation-specific or overloaded (`DPFC_CTL_FALSE_COLOR` vs `DPFC_CTL_SR_EN`), so these macros must be read alongside the per-gen programming paths in `intel_fbc.c`.
