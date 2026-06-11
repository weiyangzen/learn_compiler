# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_freq.c

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_freq.c`
Purpose and integration: helper functions to decode legacy chipset FSB and memory strap frequencies from uncore/MCHBAR registers.

Important symbols/config: `i9xx_fsb_freq()` decodes `CLKCFG`; mobile/Pineview and desktop paths use different strap constants. `ilk_fsb_freq()` reads `CSIPLL0`, and `ilk_mem_freq()` reads `DDRMPLL1`. Unknown values log debug output or fall back to defaults.

Risks and study notes: comments explicitly say these are strap-state decoders, not guaranteed actual runtime frequencies. The functions are platform-specific helpers; they do not validate broader power-state or silicon quirks.
