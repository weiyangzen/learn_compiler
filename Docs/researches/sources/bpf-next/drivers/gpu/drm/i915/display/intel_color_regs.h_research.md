# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_color_regs.h

Source group: `group-001649-54928522edd0`
Grouped report: `Docs/researches/groups/group-001649-54928522edd0_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_color_regs.h`
- Purpose: register map and bitfield definitions for display color hardware across legacy palette, pipe CSC, output CSC, CGM/WGC, degamma/gamma LUTs, and 3D LUT blocks.
- Important symbols/configuration: key groups are `GAMMA_MODE`, `PIPE_CSC_*`, `PIPE_CSC_OUTPUT_*`, `PREC_PAL_*`, `PRE_CSC_GAMC_*`, `CGM_PIPE_*`, and `LUT_3D_*`; shared encodings like `GAMMA_MODE_MODE_SPLIT` and `GAMMA_MODE_MODE_12BIT_MULTI_SEG` reuse the same bits on different generations.
- Dependencies/integration: consumed heavily by `intel_color.c`; relies on register-construction helpers from `intel_display_reg_defs.h`.
- Risks/study notes: several comments document hardware restrictions, especially IVB/HSW `PAL_PREC_INDEX` auto-increment behavior. The header is effectively part of the MMIO ABI for the driver, so any incorrect bitfield definition would corrupt programming across multiple generations.
