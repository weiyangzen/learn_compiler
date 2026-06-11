# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_vdsc_regs.h

Source group: `group-001669-cf7734d3cdb2`
Grouped report: `Docs/researches/groups/group-001669-cf7734d3cdb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vdsc_regs.h`
- Purpose: defines MMIO addresses and bitfield encoders/decoders for DSC/VDSC, DSS joiner control, PPS payload registers, SU parameters, RC thresholds, and RC range parameter registers.
- Important symbols/configuration: `DSS_CTL1/2`, `ICL_PIPE_DSS_CTL1/2`, `DSCA_PPS()/DSCC_PPS()`, `ICL_DSC0/1_PPS()`, `BMG_DSC2_PPS()`, `DSC_PPS0..18_*`, `LNL_DSC*_SU_PARAMETER_SET_0`, and the RC threshold/range register families.
- Dependencies: depends on generic display register helpers/macros from `intel_display_reg_defs.h` such as `_MMIO`, `_MMIO_PIPE`, `REG_FIELD_PREP`, `REG_GENMASK`.
- Integration role: consumed almost entirely by `intel_vdsc.c`; these macros are the hardware contract translating `drm_dsc_config` fields into register images.
- Risks: address computation differs between legacy DSCA/DSCC blocks and per-pipe ICL/BMG blocks; any wrong `pipe - PIPE_B` assumption will misaddress hardware. PPS numbering is sparse (`pps >= 12` offset skip on DSCA/DSCC).
- Study notes: pair this file side-by-side with `intel_dsc_pps_configure()` and `intel_dsc_get_pps_config()`; the mask names line up directly with write/read paths.
