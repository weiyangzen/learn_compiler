# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_combo_phy.c

Source group: `group-001649-54928522edd0`
Grouped report: `Docs/researches/groups/group-001649-54928522edd0_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_combo_phy.c`
- Purpose: initialization, verification, teardown, and lane-power management for ICL-era combo PHYs.
- Important symbols/configuration: `icl_procmon_values[]` holds reference settings keyed by process/voltage straps; `icl_combo_phys_init()/uninit()` program and verify PHY state; `intel_combo_phy_power_up_lanes()` translates DSI/DP/eDP lane topology into `PWR_DOWN_LN_*` masks.
- Dependencies/integration: uses combo-PHY MMIO definitions, VBT/BIOS presence queries, platform feature flags, power-compensation master/slave topology, and DE register helpers.
- Risks/study notes: the code is full of platform-specific exceptions (`ADL-S`, `EHL`, `DG1`, `RKL`) and relies on firmware/VBT accuracy for mux decisions. Verification is intentionally tolerant in some cases due to known IFWI issues, which means unexpected hardware state may be logged but not treated as fatal.
