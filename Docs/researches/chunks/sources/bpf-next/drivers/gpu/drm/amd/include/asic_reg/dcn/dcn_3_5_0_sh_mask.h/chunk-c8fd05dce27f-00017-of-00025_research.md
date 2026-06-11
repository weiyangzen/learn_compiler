## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is a partial view of a generated-style AMD DCN 3.5.0 register bitfield header. It defines C preprocessor constants for register field shifts and masks, using the naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There is no executable logic in the visible code; the value is in exact ABI/hardware register layout metadata.

Important symbol groups visible here:

- `DC_GPIO_AUX_CTRL_*`, `DC_GPIO_RXEN`, `DC_GPIO_PULLUPEN`, `AUXI2C_PAD_ALL_PWR_OK`: GPIO, AUX, DDC/I2C, HPD, pull-up, receiver-enable, pad power, voltage/tuning, and signal swap controls.
- `DCIO_UNIPHY{1..4}_UNIPHY_MACRO_CNTL_RESERVED*`: repeated full-register reserved masks, each exposing a 32-bit reserved field with `0xFFFFFFFFL`.
- `PWRSEQ0_*` and `PWRSEQ1_*`: panel power sequencing, GPIO power sequence enables, masks, A/Y state bits, delay registers, reference dividers, backlight PWM control, PWM period, register locking, and spare fields.
- `DSC_TOP{0..2}_*`, `DSCCIF{0..2}_*`, `DSCC{0..2}_*`: Display Stream Compression top-level clock gating, interface config, picture dimensions, slice config, PPS fields, rate-control thresholds, range QP/BPG fields, memory power control, error counters, fullness counters, and interrupt/status bits.
- `DC_PERFMON17_*`, `DC_PERFMON18_*`, and start of `DC_PERFMON19_*`: display performance monitor counter control, state, interrupt, high/low value readback, and run/stop selection fields.

Visible dependencies are only the C preprocessor and integer literal semantics; there are no includes, types, or helper macros in this chunk. Integration-wise, these macros are intended to be paired with register address definitions and register access/update helpers elsewhere. Consumers can set or extract fields by applying the mask and shift to memory-mapped display hardware registers.

Risks are mostly correctness and maintainability risks: any wrong mask or shift can program the wrong hardware bit, and the file offers no type safety or range checking. Repeated blocks for instances `0`, `1`, `2`, and power sequencers `0`, `1` must stay mechanically consistent. Full-width reserved masks should be treated carefully because “reserved” fields may not be safe to write despite being defined. The chunk begins and ends mid-file, so header guards, generation comments, earlier register groups, and the completion of `DC_PERFMON19_*` are not visible.

Study notes: read each pair as “field starts at `SHIFT` and occupies bits selected by `MASK`.” For example, `PWRSEQ0_BL_PWM_CNTL__BL_PWM_EN__SHIFT 0x1f` with mask `0x80000000L` is a one-bit enable at bit 31, while fields like `DSCC0_DSCC_PPS_CONFIG1__CHUNK_SIZE_MASK 0xFFFF0000L` occupy a multi-bit upper-half field. The repeated suffixes map the same logical hardware block across multiple instances.
