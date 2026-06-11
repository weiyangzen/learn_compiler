## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

Partial generated-style AMD DCN 3.6 register bitfield header. This chunk defines `#define` constants for register field shifts and masks, not executable logic. The naming convention is:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`

Purpose: provide bit positions and masks for programming DCN display hardware registers through AMDGPU display driver register helpers.

Important visible register groups:

- `MPCC_MCM1/2/3_*`: Multi-Plane Compositor color-management blocks.
  - Shaper LUT controls: `MPCC_MCM*_MPCC_MCM_SHAPER_*`
  - Shaper RAM A/B region programming: `SHAPER_RAMA_*`, `SHAPER_RAMB_*`
  - 3D LUT programming: `MPCC_MCM*_MPCC_MCM_3DLUT_*`
  - 1D LUT programming: `MPCC_MCM*_MPCC_MCM_1DLUT_*`
  - Memory power controls: `MPCC_MCM*_MPCC_MCM_MEM_PWR_CTRL__*`
- `MPC_OUT0..3_*`: MPC output mux, denorm clamp, and output color-space conversion fields.
  - Output mux/rate control: `MPC_OUT*_MUX__*`
  - Denorm clamp ranges and mode: `MPC_OUT*_DENORM_*`
  - OCSC coefficient format and matrix coefficient pairs: `MPC_OUT*_CSC_*`
- `ABM0_*`: Adaptive Backlight Management and PWM state/configuration.
  - Backlight levels/duty cycle: `ABM0_BL1_PWM_*`
  - ABM enable/control and update timing: `ABM0_BL1_PWM_ABM_CNTL`, `ABM0_BL1_PWM_BL_UPDATE_SAMPLE_RATE`
  - ACE threshold/slope/offset programming: `ABM0_DC_ABM1_ACE_*`
  - Histogram/readback/update-lock controls: `ABM0_DC_ABM1_HGLS_*`, partially visible at chunk end.

Dependencies are implicit: this header has no visible includes or functions in the chunk. Its macros are intended for C preprocessor use by AMD display register access code that composes 32-bit MMIO register values.

Integration role: this is hardware ABI surface inside the kernel driver. The exact shift/mask values encode the DCN 3.6 register layout; driver code depends on them to write packed fields correctly for color management, LUT loading, compositor output routing, CSC, denormalization, PWM, and ABM behavior.

Risks:

- Manual edits are high risk: a wrong mask or shift silently programs the wrong hardware bits.
- Many blocks are near-identical across instances `MCM2` and `MCM3`, increasing copy/paste mismatch risk.
- Several fields share packed 32-bit registers, e.g. low/high 16-bit coefficient pairs and region-pair LUT offsets; callers must clear and set fields using masks correctly.
- Some status/control fields appear adjacent, such as `*_CURRENT`, `*_LOCK`, `*_UPDATE_PENDING`, and missed-frame clear bits; confusing readback/status fields with writable control fields can cause subtle display bugs.
- Chunk ends mid-definition at `ABM0_DC_ABM1_HG_MISC_CTRL__ABM1_HG_BIN_BITWIDTH_SIZE_SEL_MASK`, so analysis of that register group is incomplete.

Study notes:

- Repeated region registers use a stable layout: first region offset at shift `0x0`, segment count at `0xc`, second region offset at `0x10`, segment count at `0x1c`, with masks like `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, `0x70000000L`.
- LUT index/data widths are visible from masks: shaper LUT index is 8 bits, 1D LUT index is 9 bits, 3D LUT index is 11 bits.
- Several color data paths use per-channel R/G/B registers plus RAM A/B double-buffer style naming, suggesting callers must select/update the intended bank consistently.
- `L` suffix constants are long integer literals; they are still intended as 32-bit register masks in this context.
