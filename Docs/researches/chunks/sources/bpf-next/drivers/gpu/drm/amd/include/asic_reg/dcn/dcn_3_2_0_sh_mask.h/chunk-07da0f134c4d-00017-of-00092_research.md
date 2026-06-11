## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 register bitfield header. It defines `#define` constants for register field shifts and masks, used by DRM AMD display code to pack, unpack, read, and update MMIO register fields. The visible region covers DCIO, GPIO/DDC/AUX/HPD, UNIPHY reserved macro control, panel power sequencing, backlight PWM, and DSC compressor register fields.

Important symbol patterns:

- Every field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Masks are 32-bit literal constants with `L` suffix, usually matching the width implied by the shift.
- Address block comments group related hardware register spaces, including:
  - `dcn_dc_dcio_dcio_dispdec`
  - `dcn_dc_dcio_dcio_chip_dispdec`
  - `dcn_dc_dcio_dcio_uniphy{0..4}_dispdec`
  - `dcn_dc_pwrseq0_dispdec_pwrseq_dispdec`
  - `dcn_dc_dsc0_dispdec_dscc_dispdec`

Key configuration areas visible:

- Link encoder selection:
  - `DIO_LINK[A-F]_CNTL__ENC_TYPE_SEL`
  - `HPO_HDMI_ENC_SEL`
  - `HPO_DP_ENC_SEL`
- Clock/test routing and soft reset:
  - `DCIO_CLOCK_CNTL`
  - `DC_REF_CLK_CNTL`
  - `DCIO_SOFT_RESET`
- UNIPHY channel crossbar routing:
  - `UNIPHY[A-E]_CHANNEL_XBAR_CNTL`
- GPIO control for generic pins, DDC/I2C, VGA DDC, genlock/swaplock, HPD, AUX, pullups, drive strength, RX enable, impedance, slew, bias, comparator, and pad power status.
- Panel power sequencing:
  - `DC_GPIO_PWRSEQ_*`
  - `PANEL_PWRSEQ_CNTL`
  - `PANEL_PWRSEQ_STATE`
  - `PANEL_PWRSEQ_DELAY1/2`
  - `PANEL_PWRSEQ_REF_DIV1/2`
- Backlight PWM:
  - `BL_PWM_CNTL`
  - `BL_PWM_CNTL2`
  - `BL_PWM_PERIOD_CNTL`
  - `BL_PWM_GRP1_REG_LOCK`
- DSC compressor/PPS setup:
  - `DSCC0_DSCC_CONFIG*`
  - `DSCC0_DSCC_STATUS`
  - `DSCC0_DSCC_INTERRUPT_CONTROL_STATUS`
  - `DSCC0_DSCC_PPS_CONFIG0` through partial `PPS_CONFIG21`

Dependencies are implicit C preprocessor use only. This header has no functions or includes in the visible chunk; consumers likely include it alongside register address headers and helper macros that combine `_SHIFT`/`_MASK` definitions for register programming.

Integration role: this file is ABI/binary-tooling-relevant because these constants encode hardware register layouts. Display bring-up, hotplug detection, AUX/DDC transactions, panel sequencing, backlight control, and DSC programming depend on exact bit positions. Any mismatch can produce incorrect MMIO writes without compiler diagnostics.

Risks:

- The chunk begins mid-definition and ends mid-definition, so this is not a complete parseable view.
- The final visible line `DSCC0_DSCC_PPS_CONFIG21__RANGE_MIN_QP12_MASK` is incomplete in the chunk.
- Many repeated blocks are mechanically generated; manual edits are high risk because small mask/shift mistakes can silently corrupt unrelated fields.
- Some fields use multi-bit masks with non-obvious widths, especially AUX/DDC/HPD analog tuning and DSC PPS rate-control fields.
- `0xFFFFFFFFL` reserved masks for UNIPHY macro controls indicate full-register reserved placeholders; writing these blindly would be risky unless higher-level code knows the intended hardware contract.

Study notes:

- Treat this as register metadata, not executable logic.
- Pair each `*_MASK` with its corresponding `*_SHIFT`; do not derive widths by name alone.
- For DSC, compare fields against the DSC PPS structure when studying encoder programming paths.
- For GPIO/DDC/AUX/HPD behavior, focus on the grouped mask/A/EN/Y register sets: mask/control, output value, enable, and readback/value semantics are separated by register.
- For panel/backlight work, the visible `PANEL_PWRSEQ_*` and `BL_PWM_*` fields are the key bridge between display timing state and physical panel power/backlight signals.
