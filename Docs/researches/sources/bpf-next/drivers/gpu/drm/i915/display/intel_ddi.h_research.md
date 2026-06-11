# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_ddi.h

Source group: `group-001651-5d5f7e0a0254`
Grouped report: `Docs/researches/groups/group-001651-5d5f7e0a0254_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_ddi.h`
- Purpose: public interface for DDI operations used elsewhere in the display stack.
- Important symbols/configuration: exports register helpers (`dp_tp_ctl_reg()`), lifecycle helpers (`intel_ddi_enable_clock()`, `intel_ddi_disable_clock()`, `intel_ddi_enable_transcoder_func()`), status helpers (`intel_ddi_get_hw_state()`, `intel_ddi_connector_get_hw_state()`, `intel_ddi_wait_for_fec_status()`), config helpers (`intel_ddi_set_dp_msa()`, `intel_ddi_compute_min_voltage_level()`, `intel_ddi_level()`), and init/sanitization entry points (`intel_ddi_init()`, `intel_ddi_sanitize_encoder_pll_mapping()`).
- Dependencies: depends on forward-declared display, encoder, DPLL, connector, and atomic-state types; includes only `i915_reg_defs.h`, so it is intentionally a thin boundary header.
- Integration role: defines the callable DDI surface for the rest of i915 display code while hiding most implementation details inside `intel_ddi.c`.
- Risks: the header exposes many sequencing-sensitive helpers without expressing ordering constraints in types. Correct use depends on caller knowledge of power, transcoder, and connector state.
- Study notes: treat this as the index of cross-file DDI responsibilities; almost every exported symbol maps directly to a major stage in `intel_ddi.c`.
