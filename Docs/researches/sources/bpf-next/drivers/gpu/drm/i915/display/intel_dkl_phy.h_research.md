# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dkl_phy.h

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dkl_phy.h`
- Purpose: public header for the Dekel PHY access helpers and the `struct intel_dkl_phy_reg`-based API.
- Important details: it includes `intel_dkl_phy_regs.h` so callers can construct typed PHY register identifiers and then use the serialized accessors from `intel_dkl_phy.c`. Study note: this header intentionally exposes only primitive access operations, keeping higher-level PHY policy elsewhere.
