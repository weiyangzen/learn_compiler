# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_combo_phy.h

Source group: `group-001649-54928522edd0`
Grouped report: `Docs/researches/groups/group-001649-54928522edd0_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_combo_phy.h`
- Purpose: exported combo-PHY control API.
- Important symbols/configuration: init/uninit plus `intel_combo_phy_power_up_lanes()`.
- Dependencies/integration: called from display bring-up and link-training paths that need PHY ownership and lane masking.
- Risks/study notes: the API surface shows this module owns only common PHY state, not per-protocol training details.
