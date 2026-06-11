# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power_well.c

Source group: `group-001654-e6ba7b10e23d`
Grouped report: `Docs/researches/groups/group-001654-e6ba7b10e23d_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power_well.c`
- Purpose: concrete implementation of power-well operations across generations. It handles enable/disable/sync/is-enabled behavior, DC-state transitions tied to the `DC_off` well, AUX/DDI special cases, Valleyview/Cherryview PUNIT/DPIO flows, and exported ops tables.
- Important symbols: generic helpers `lookup_power_well()`, `intel_power_well_get()/put()/sync_hw()`, `intel_power_well_is_enabled*()`. Platform ops implementations include `hsw_power_well_*`, `gen9_dc_off_power_well_*`, `icl_aux_power_well_*`, `xelpdp_aux_power_well_*`, `xe2lpd_pica_power_well_*`, `vlv_*`, `chv_*`. DC-state APIs exported from here include `gen9_set_dc_state()`, `gen9_enable_dc5()`, `skl_enable_dc6()`, `bxt_enable_dc9()`, `gen9_disable_dc_states()`.
- Dependencies: deep coupling to MMIO/register definitions, runtime PM assumptions, DMC/DMC wakelock helpers, IRQ/hotplug/PHY code, pcode interfaces, PUNIT sideband access, and platform workarounds.
- Integration role: descriptor data in `intel_display_power_map.c` points at the ops tables defined here; `intel_display_power.c` uses the generic get/put functions and some exported DC-state helpers.
- Behavior highlights: Haswell-style wells use request/state registers and may be influenced by BIOS/KVMR/debug/DMC requesters. ICL/TGL AUX wells have complex combo-PHY vs Type-C vs Thunderbolt logic. DC-off well enable/disable is inverted relative to deep power states: enabling the well disables deep DC states so registers/resources are usable.
- Risks: hardware sequencing is fragile and full of platform-specific caveats. The code contains many assertions, polling timeouts, and workaround hooks, which is a strong signal that ordering mistakes can hang hardware or leave state mismatched. `lookup_power_well()` intentionally degrades to “warn and return first well,” which avoids crashes but can mask upstream mapping bugs.
- Study notes: split reading by abstraction: generic well helpers first, Haswell request-bit model second, DC-state control third, then older VLV/CHV paths and newer AUX/PICA paths. The exported `const struct i915_power_well_ops` objects at the end summarize which implementation each platform mapping uses.
