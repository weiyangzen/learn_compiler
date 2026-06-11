# Research: sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_wm_regs.h

Source group: `group-001646-258903585231`
Grouped report: `Docs/researches/groups/group-001646-258903585231_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_wm_regs.h`
- Purpose: central register and bitfield definitions for legacy watermark/FIFO/DDL programming.
- Important symbols: `DSPARB*`, `DSPFW1..9`, `DSPHOWM*`, `VLV_DDL()`, Ironlake `WM0_PIPE_ILK()` / `WM{1,2,3}_LP_ILK`, plus FIFO sizes and watermark maxima like `I915_FIFO_SIZE`, `PINEVIEW_MAX_WM`, `VALLEYVIEW_MAX_WM`.
- Dependencies/config: builds on `intel_display_reg_defs.h` macros such as `_MMIO`, `_MMIO_PORT`, `REG_FIELD_PREP`, `REG_GENMASK`.
- Integration role: the implementation file uses these definitions for both programming and reverse readout of watermark state, including odd platform-specific register layouts.
- Risks: several comments signal non-obvious ABI quirks, eg. `DSPFW7_CHV` / `DSPFW9_CHV` “wtf” mappings and mixed-width high-bit packing in `DSPHOWM`; wrong mask/shift use would silently corrupt watermark programming.
- Study notes: treat this as the hardware contract for `i9xx_wm.c`; understanding register packing macros explains much of the write/read helper logic.
