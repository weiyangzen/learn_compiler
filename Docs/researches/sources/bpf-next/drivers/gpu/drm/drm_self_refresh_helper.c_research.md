# Research: sources/bpf-next/drivers/gpu/drm/drm_self_refresh_helper.c

Source group: `group-001636-8f58b2d95908`
Grouped report: `Docs/researches/groups/group-001636-8f58b2d95908_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_self_refresh_helper.c`
- Purpose: helper framework for panel self-refresh (PSR/SR) built on atomic commits and delayed work.
- Important symbols: per-CRTC `drm_self_refresh_data` with delayed `entry_work` and EWMA averages; work handler `drm_self_refresh_helper_entry_work()` builds an atomic commit that sets `self_refresh_active`; public helpers `drm_self_refresh_helper_update_avg_times()`, `..._alter_state()`, `..._init()`, `..._cleanup()`.
- Dependencies/integration/risks: depends on atomic state helpers, modeset locking/backoff, connector `self_refresh_aware`, and EWMA timing macros. Study the hidden-to-userspace model: normal commits can be rewritten to force modesets when exiting SR, and entry delay is derived from averaged entry/exit costs. Risk areas are delayed-work races during teardown, atomic retry paths, and drivers needing to reject SR-capable states in `atomic_check` when hardware/panel cannot actually enter SR.
