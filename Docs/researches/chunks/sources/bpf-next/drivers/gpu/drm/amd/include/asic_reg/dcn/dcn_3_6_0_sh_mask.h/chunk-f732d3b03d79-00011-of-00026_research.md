## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.6 register field header. It defines `_SHIFT` and `_MASK` macros for bitfield access in display hardware registers, not executable logic. The visible range covers large parts of OPP/ABM/FMT/ODM/OTG-related display blocks.

Purpose: provide symbolic bit positions and masks for MMIO register programming. Driver code can compose or extract register fields using names like `FMT0_FMT_CONTROL__FMT_PIXEL_ENCODING_MASK` and `FMT0_FMT_CONTROL__FMT_PIXEL_ENCODING__SHIFT`.

Important visible register groups:

- `ABM0` through `ABM3`: Adaptive Backlight Management / backlight PWM and histogram/luma statistics fields.
  - PWM levels: ambient, user, target/current ABM level, final/min duty cycle.
  - ABM controls: `BL1_PWM_USE_ABM_EN`, ambient-level enable, auto-update, auto final duty-cycle calculation.
  - Histogram/luma fields: `HG_RESULT_1` through `HG_RESULT_24`, `LS_SUM_OF_LUMA`, min/max luma, filtered min/max, pixel counts.
  - Lock/update bits: `ABM1_HGLS_REG_LOCK`, `ABM1_ACE_LOCK`, update-pending, frame-start update, readback double-buffer value enable.
- `DPG0` through `DPG3`: Display Pattern Generator fields.
  - Controls include enable, mode, dynamic range, bit depth, horizontal/vertical resolution, field polarity.
  - Pattern dimensions, colors, offsets, status, and OPP pipe CRC result registers.
- `FMT0` through `FMT3`: Formatter fields.
  - Clamp lower/upper values for RGB components.
  - Dynamic expansion enable/mode.
  - Pixel encoding, subsampling mode/order, dithering, truncation, FRC selection, random seeds, clamp format, 4:2:0 memory power control, 4:2:2 left-edge handling.
- `OPPBUF0` through `OPPBUF3`: OPP buffer configuration.
  - Active width, segmentation, overlap pixels, pixel repetition, double-buffer pending.
  - 3D spacing and dummy RGB data fields.
- `OPP_PIPE0` through `OPP_PIPE3`: OPP pipe clock/digital bypass controls.
- `OPP_PIPE_CRC0` through `OPP_PIPE_CRC3`: CRC enable, continuous mode, stereo/interlace modes, pixel/source select, one-shot pending, CRC mask.
- `DSCRM0` through `DSCRM3`: DSC forward configuration.
  - Forward enable, OPP pipe source, double-buffer pending, enable status.
- `OPP_TOP_CLK_CONTROL` and `OPP_ABM_CONTROL`: top-level OPP clock gating/status and ABM BLPWM selection.
- `DC_PERFMON16`: performance counter and perfmon control/state/value fields.
- `ODM0` through `ODM3`: OPTC input/global controls for ODM.
  - Soft reset, underflow interrupt/status/clear/current flags, data source segment mapping, DSC/data format, bytes-per-pixel, width/slice width, input clock control, memory config, spare register, underflow threshold.
- Start of `OTG0`: timing generator fields.
  - Horizontal/vertical totals, blanking, sync A, timing divider, variable refresh total controls, vertical count stop, vsync/total interrupt status, trigger A control begins but is truncated.

Dependencies and integration role: this header depends on C preprocessor inclusion by AMD DRM DCN register programming code. The visible macros are ABI/binary-tooling relevant because they encode hardware register layouts: changing a mask or shift changes MMIO bit programming. There are no functions, structs, includes, or runtime dependencies visible in this chunk.

Risks:

- This chunk starts mid-definition and ends mid-definition, so nearby context such as include guards, address macros, helper macros, or continuation fields is not visible.
- Many repeated blocks differ only by instance prefix (`ABM1`, `ABM2`, `FMT0`, `FMT1`, etc.); copy-generation errors are hard to spot manually.
- Some `ABM2`/`ABM3` fields still use internal field names like `ABM1_HGLS_REG_LOCK`; that may be intentional shared hardware naming, but it is a point to verify against the register spec before editing.
- Masks with high bits, especially `0x80000000L`, rely on consistent integer width/sign handling in downstream macro use.
- Lock, update-pending, interrupt-ack, and clear bits are sensitive: incorrect writes can cause missed frame updates, stale double-buffered values, or lost interrupt/status information.

Study notes: treat this file as generated hardware contract data. To understand behavior, search consumers for these macro prefixes rather than reading this file linearly. Useful entry points would be code using `ABM*_`, `FMT*_FMT_BIT_DEPTH_CONTROL`, `OPP_PIPE_CRC*_`, `ODM*_OPTC_DATA_SOURCE_SELECT`, and `OTG0_OTG_*` macros.
