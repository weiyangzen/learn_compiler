# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/df_v3_6.c

Source group: `group-001337-24f816f90142`
Grouped report: `Docs/researches/groups/group-001337-24f816f90142_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/df_v3_6.c`
Purpose: richer Data Fabric v3.6 backend adding DF perfmon support, FICA indirect access, hash-status discovery, RAS poison-mode query, MGCG control, and channel-count helpers.

Important symbols/configuration:
- Perfmon constants/macros: `DF_V3_6_MAX_COUNTERS`, `DF_V3_6_GET_EVENT/INSTANCE/UNITMASK`, `DF_V3_6_PERFMON_OVERFLOW`, deferred-arm timing constants.
- Indirect access helpers: `df_v3_6_get_fica()`, `df_v3_6_set_fica()`, `df_v3_6_perfmon_rreg()/wreg()`.
- Sysfs surface: `DEVICE_ATTR(df_cntr_avail, ...)` and `df_v3_6_get_df_cntr_avail()`.
- Perfmon state management: `df_v3_6_pmc_add_cntr()`, `_release_cntr()`, `_start()`, `_stop()`, `_get_count()`, address/control derivation helpers.
- Hash discovery: `df_v3_6_query_hashes()`.
- RAS poison inspection: `df_v3_6_query_ras_poison_mode()`.

Dependencies:
- Uses NBIO callbacks for indexed PCIe register/data windows and `adev->reg.pcie.lock` for atomic indirect access.
- Depends on SOC15 DF register headers, DRM logging, sysfs device-file APIs, and `adev->df_perfmon_config_assign_mask`.
- Exposed via `df_v3_6_funcs`.

Integration role:
- Central DF implementation for Vega20/Arcturus-class parts, especially for perf counters consumed through generic AMDGPU DF perfmon hooks.
- Provides a driver-visible sysfs probe point for free DF counters.

Risks:
- Deferred perfmon rearm path in `df_v3_6_pmc_get_count()` uses zero-initialized `lo_val/hi_val` instead of rebuilding control values, which looks like a logic bug or at least a suspicious silent dependency.
- Perfmon support is ASIC-gated inside switch statements; unsupported ASICs mostly no-op instead of failing loudly.
- Counter assignment state is held in `adev->df_perfmon_config_assign_mask` without obvious locking in this file.
- `device_create_file()` failure is logged but not fatal, so user-visible perfmon availability may differ from driver capability.
- Several helpers depend on exact indirect-access ordering; any deviation can corrupt the DF finite-state machine per comments.

Study notes:
- Best read as two subsystems: generic DF helpers first, perfmon allocator/programmer second.
- The counter model is “assign one of four hardware counters to a 24-bit config key, then derive control/read SMN addresses from counter index”.
- Compare poison/hash handling here with v4.x files: later revisions prune features heavily.
