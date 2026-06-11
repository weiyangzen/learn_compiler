# Research: sources/bpf-next/drivers/gpu/drm/i915/display/vlv_clock.c

Source group: `group-001670-2bac7a729310`
Grouped report: `Docs/researches/groups/group-001670-2bac7a729310_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/vlv_clock.c`

Purpose: Valleyview clock-query helpers that read sideband/CCK registers and cache stable display clock frequencies.

Important symbols/configuration:
- `vlv_clock_get_hpll_vco()` reads `CCK_FUSE_REG`, decodes HPLL VCO via `vco_freq[]`, and caches `display->vlv_clock.hpll_freq`.
- `vlv_clock_get_cck()` is the common divider-based reader for CCK-controlled clocks, warning if status indicates an update in progress.
- Derived clock getters: `vlv_clock_get_hrawclk()`, `vlv_clock_get_czclk()`, `vlv_clock_get_cdclk()`, `vlv_clock_get_gpll()`; `czclk` is cached similarly to HPLL.

Dependencies:
- `vlv_sideband.h` for `vlv_cck_get/read/put` and register constants.
- `intel_display_types.h` / `intel_display_core.h` for `intel_display` and cached clock storage.

Integration role:
- Provides low-level frequency discovery to other VLV display code without exposing raw sideband access everywhere.

Risks:
- File-level FIXME notes caching is implicit and timing-sensitive: the first read must happen while hardware registers are readable and stable.
- Divider/status mismatch only warns; callers still receive computed values.

Study notes:
- The helper pattern is simple: read reference clock once, then derive downstream clocks via sideband dividers. The comments indicate initialization ordering is the real maintenance concern.
