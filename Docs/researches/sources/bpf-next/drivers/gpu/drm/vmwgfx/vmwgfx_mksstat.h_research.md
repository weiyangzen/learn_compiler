# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_mksstat.h

Source group: `group-001828-5f073c9eec93`
Grouped report: `Docs/researches/groups/group-001828-5f073c9eec93_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_mksstat.h`
- Purpose: compile-time gated support macros/helpers for kernel-internal mksGuestStat timing counters.
- Important symbols: `mksstat_kern_stats_t` currently defines `MKSSTAT_KERN_EXECBUF` and `MKSSTAT_KERN_COTABLE_RESIZE`; page-layout helpers compute where stats/info/strings live relative to the descriptor page set.
- Core mechanism: `MKS_STAT_TIME_DECL/PUSH/POP` wraps timed regions, finds a per-pid kernel slot, tracks nesting via `mksstat_kern_top_timer`, and updates `MKSGuestStatCounterTime` counters with `rdtsc()` deltas.
- Dependencies/integration: only active under `CONFIG_DRM_VMWGFX_MKSSTATS`; expects `dev_priv` fields such as `mksstat_kern_pids/pages/top_timer` and a function `vmw_mksstat_get_kern_slot()`.
- Risks/study notes: macros assume `dev_priv` and `current` are in scope; timing is x86-style `rdtsc()` based and nesting compensation subtracts child time from parent `selfCycles`, so misuse around reentrancy or slot churn can skew accounting.
