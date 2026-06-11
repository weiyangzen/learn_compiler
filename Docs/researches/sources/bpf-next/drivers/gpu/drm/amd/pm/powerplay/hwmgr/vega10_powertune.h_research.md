# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_powertune.h

Source group: `group-001589-50cdaaf19ff7`
Grouped report: `Docs/researches/groups/group-001589-50cdaaf19ff7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_powertune.h`
- Purpose: public interface and small type definitions for Vega10 power-tune / DIDT support.
- Important symbols/configuration: `enum vega10_pt_config_reg_type`, `enum vega10_didt_config_reg_type`, feature-bit macros `POWERCONTAINMENT_FEATURE_*`, and record layouts `struct vega10_pt_config_reg`, `struct vega10_didt_config_reg`, `struct vega10_pt_defaults`.
- Integration role: declares the functions implemented in `vega10_powertune.c`, including power containment, DIDT enable/disable, and PPTable initialization hooks.
- Dependencies: depends on `struct pp_hwmgr` and shared PowerPlay type definitions from the wider hwmgr layer.
- Risks: this header exposes ABI-like struct layouts used for register tables; field ordering matters. `vega10_pt_defaults` is declared here but not used in the visible subset.
- Study notes: `vega10_pt_config_reg_type` and `vega10_didt_config_reg_type` separate direct MMIO / SMC-indirect concepts from DIDT-specific indirect register spaces.
