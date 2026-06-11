# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_lvds_regs.h

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_lvds_regs.h`
Purpose: LVDS and PCH_LVDS register/bit definitions. Important symbols: `LVDS_PORT_EN`, pipe-select fields, dither/sync/border bits, A/B channel power fields, and `LVDS_DETECTED`. Integration role: consumed by `intel_lvds.c` for both state readout and programming. Study note: semantics around A3/B0-B3/CLKB power encode panel bit depth and dual-channel topology.
