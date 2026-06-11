# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_clock_gating.c

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_clock_gating.c`
- Purpose: platform-specific clock-gating and hardware-workaround programming for Intel display/GT blocks during init.
- Important symbols: per-platform init functions (`gen9_init_clock_gating`, `bdw_init_clock_gating`, `bxt_init_clock_gating`, etc.), `intel_clock_gating_init()` to run the chosen hook, and `intel_clock_gating_hooks_init()` to select a function table by platform macros.
- Dependencies/configuration: heavily register-driven via `intel_uncore_{read,write,rmw}`, platform detection macros (`IS_SKYLAKE`, `GRAPHICS_VER`), display/GT register headers, and PCH/display helpers.
- Integration role: centralizes a large set of WA programming sequences keyed by platform generation/stepping; other init code just calls the generic hook entrypoints.
- Risks: sequencing and platform guards matter because many writes are workaround-specific and some are stepping-limited; wrong selection can cause hangs, underruns, or display corruption.
- Study notes: this file is best read as a platform dispatch table plus per-platform WA bundles. `gen9_init_clock_gating()` is a shared base for several later platforms.
