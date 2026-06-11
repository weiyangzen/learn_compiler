## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register bitfield header. It defines `#define` constants for register field shifts and masks, used by DRM/AMD display code to compose, extract, and update MMIO register fields without hard-coded bit arithmetic at call sites. The visible slice starts mid-file and ends mid-definition, so it should be treated as a partial view only.

Important symbol groups visible here:

- `UNIPHY{B..G}_LINK_CNTL` and `UNIPHY{B..G}_CHANNEL_XBAR_CNTL`: per-UNIPHY lane inversion, channel crossbar source, and PHY channel enable fields.
- `DCIO_*`: display IO straps, debug, soft reset, pattern generation, GSL/genlock/swaplock pad control, GPIO pad controls, AUX/DDC controls, HPD controls, I2S/SPDIF GPIO, pull-up/RX enable, drive strength, impedance, and power-good fields.
- `DCIO_UNIPHY{0..3}_UNIPHY_MACRO_CNTL_RESERVED{0..57}`: reserved full-register masks for UNIPHY macro control blocks, all using shift `0x0` and mask `0xFFFFFFFFL`.
- `DC_GPIO_PWRSEQ_*`, `PANEL_PWRSEQ_*`, `BL_PWM_*`, `PWRSEQ_*`: panel power sequencing, backlight PWM timing/control, register locking, and power-sequencer debug/spare definitions.
- `DSCC0_DSCC_*`: Display Stream Compression controller fields, including DSC config, PPS config registers, interrupt status/control, memory power state, error counters, fullness levels, and test/debug registers.

Dependencies are implicit preprocessor consumers: C source and other AMD display headers will include this file and pair these masks with register address definitions from companion ASIC register headers. There are no functions, types, includes, or runtime logic in this chunk.

Integration role: this file is ABI/binary-tooling-relevant because these constants encode hardware register layouts. Driver code depends on exact shift/mask values when programming display PHY routing, GPIO/DDC/AUX/HPD behavior, panel power sequencing, PWM backlight behavior, and DSC compression state. Any incorrect value can silently write the wrong hardware bits.

Risks and cautions:

- The file is highly repetitive and likely machine-generated; manual edits are risky.
- Several masks use high bits such as `0x80000000L` and `0xFFFFFFFFL`; consumers should avoid signedness surprises when assigning to signed integer types.
- Reserved fields are exposed as full-register masks, but their names indicate they should not be casually modified.
- Interrupt status fields include separate `*_OCCURRED` and `*_CLEAR` masks; using the wrong side could miss or unintentionally clear events.
- This chunk begins and ends mid-file, so header guards, includes, address definitions, and later DSCC debug constants are not visible.

Study notes: read symbol names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The mask width shows the field size; the shift shows the LSB position. For example, `BL_PWM_CNTL__BL_PWM_EN_MASK` is bit 31, while `BL_PWM_CNTL__BL_ACTIVE_INT_FRAC_CNT_MASK` covers bits 0-15. Matching numbered blocks such as DDC1-DDC6 or AUX1-AUX6 usually share identical layouts with only the instance number changed.
