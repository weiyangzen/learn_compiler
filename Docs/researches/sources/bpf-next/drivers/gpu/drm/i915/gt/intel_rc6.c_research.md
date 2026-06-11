# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_rc6.c

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_rc6.c`
- Purpose: supports GPU RC6 low-power state setup, enable/disable, residency accounting, BIOS/setup validation, and runtime-PM coordination.
- Important symbols/configuration: generation-specific enable paths (`gen11_rc6_enable`, `gen9_rc6_enable`, `gen6_rc6_enable`, `vlv/chv_rc6_*`), `rc6_supported()`, `intel_rc6_init()/enable()/disable()/park()/unpark()/fini()`, `intel_rc6_residency_ns/us()`, `intel_check_bios_c6_setup()`.
- Dependencies/integration: touches uncore power registers, PCODE, runtime PM, engine idle limits, GT/GuC policy, stolen memory or reserved objects for PCTX, display reset interactions, and platform-specific residency counters.
- Risks/study notes: RC6 enablement is heavily gated by BIOS/platform state and workarounds; bad configuration can break power management or corrupt context state. Residency logic includes wrap handling and special 40-bit VLV/CHV counters.
