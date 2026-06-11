## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`

This chunk is a generated-style AMD DCN 3.6 register-offset header. It contains only preprocessor `#define` constants mapping display hardware register names to numeric offsets plus matching `_BASE_IDX` selector constants. The visible region covers display output/backlight, output pixel processing, timing generator, hot-plug detect, DisplayPort, HDMI/TMDS digital encoder, CRC, and perf-monitor blocks.

Important symbol groups:

- `regABM2_*`, `regABM3_*`: Adaptive Backlight Management/PWM and luminance/histogram-related registers, including ambient light, user level, target/current ABM level, duty cycle, ACE slopes/thresholds, luma statistics, histogram bin/result registers, and `BL_MASTER_LOCK`. These use `_BASE_IDX 3`.
- `regDPG[0-3]_*`: Display Pattern Generator controls, ramp/dimensions/color/status, and OPP pipe CRC result registers.
- `regFMT[0-3]_*`: Formatter controls for clamp components, dynamic expansion, bit depth, dither seeds, stereo side-by-side, 4:2:0 memory mapping, and 4:2:2 control.
- `regOPPBUF[0-3]_*`, `regOPP_PIPE[0-3]_*`, `regOPP_PIPE_CRC[0-3]_*`: Output pixel processor buffer, pipe, and pipe CRC controls.
- `regDSCRM[0-3]_DSCRM_DSC_FORWARD_CONFIG`: DSC forward configuration registers.
- `regODM[0-3]_*`: OPTC input/ODM registers for data source, format, bytes per pixel, width, clock, memory config, and underflow threshold.
- `regOTG[0-3]_*`: Output Timing Generator register sets. These are large repeated blocks for timing totals, blank/sync ranges, trigger controls, stereo/interlace/status counters, interrupts, CRC windows/data, global sync/update controls, dynamic refresh rate controls, DTO constants, DSC start position, and pipe update status.
- `regOTG_CRC32[0-3]_*`: 32-bit CRC readback data registers for R/G/B/C channels and AES-related CRC data.
- `regHPD[0-4]_*`: Hot Plug Detect interrupt/status/control/filter/fast-train controls.
- `regDP[0-2]_*`: DisplayPort link, pixel format, MSA, stream, DPHY training/CRC/PRBS/scramble, secondary data/audio packet, MSE/MST-related, DSC, metadata, ALPM, GSP, and symbol counter registers. The `DP2` block is cut off mid-symbol at the end of the chunk.
- `regDIG[0-1]_*`: Digital encoder frontend/backend, HDMI packet/audio/infoframe/generic packet/ACR controls, AFMT, TMDS controls, and DIG version registers.
- `regDC_PERFMON16_*`, `regDC_PERFMON17_*`: Display performance counter control/state/value registers.

Dependencies and integration role are implicit in the macro naming: this header is meant to be included by AMDGPU/DCN display code that uses symbolic register names rather than raw numeric offsets. The paired `_BASE_IDX` values likely select register base arrays used by register access helpers, while the main constants provide register indices/offsets. No functions, types, includes, or conditional compilation are visible in this chunk.

Risks:

- These constants are hardware ABI-like data. A wrong offset or base index can cause reads/writes to the wrong MMIO register, with display bring-up, link training, interrupt, CRC, or power-management failures.
- The repeated per-instance blocks are similar but not always trivially contiguous; editing by hand risks copy/paste errors.
- Some names preserve apparent hardware spelling, e.g. `DRR_CONTOL2`; consumers may depend on that exact macro name.
- This is a partial chunk, beginning in the middle of a file and ending mid-`DP2` definition, so include guards, generation provenance, and subsequent related register blocks are not visible.

Study notes:

- Treat this as register-map data, not behavioral code.
- Compare instance patterns by base address comments: OPP/FMT/DPG blocks advance per instance; OTG blocks advance by larger strides; DP/DIG blocks use separate base comments.
- When tracing driver behavior, search for these macro names in register tables or `REG_*` access wrappers rather than expecting direct logic here.
- Avoid deriving field meanings from this file alone; bit masks/shifts are normally defined in companion headers, while this file provides offsets only.
