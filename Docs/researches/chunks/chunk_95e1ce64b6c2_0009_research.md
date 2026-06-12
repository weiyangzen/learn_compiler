# Chunk Research: chunk_95e1ce64b6c2_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 17688-19906

## Scope

This chunk is a generated DCN 3.5.1 shift/mask header slice. It defines C preprocessor constants for register bitfield positions (`__SHIFT`) and bitfield masks (`_MASK`) only. There are no functions, structs, enums, inline helpers, or executable statements in the requested range.

The range starts inside the `DC_PERFMON11_PERFMON_CVALUE_INT_MISC` field list, covers the full display pipe 2 and pipe 3 DPP/CNVC/DSCL/CM mask surfaces, covers full `DC_PERFMON12` and `DC_PERFMON13` performance monitor field groups, and then enters the first output formatter instance (`FMT0`) through most of `FMT0_FMT_BIT_DEPTH_CONTROL`.

## APIs And Data Defined

The public API surface is a large set of macro constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. These are consumed by AMD display register table macros and MMIO helper code to pack, update, and extract fields from 32-bit hardware registers.

Major visible register families include:

- `DC_PERFMON11`, `DC_PERFMON12`, and `DC_PERFMON13` performance counter fields. The chunk includes counter event selection, counted-value selection, increment/run-enable modes, hardware stop controls, counter state selectors for counters 0-7, perfmon state/report count, counter-off interrupt enable/status/ack, current-value high/low reads, and per-counter interrupt status/ack fields.
- `DPP_TOP2` and `DPP_TOP3` top-level display pipe controls. These cover DPP clock enable and gate-disable controls, soft reset bits for `CNVC`, `DSCL`, `CM`, and `OBUF`, DPP CRC values and CRC configuration, and host read rate control.
- `CNVC_CFG2` and `CNVC_CFG3` canvas/configuration converter fields. These include surface pixel format, alpha-plane enable, format expansion/conversion/bypass/crossbar controls, floating-point bias/scale coefficients for RGB, color keyer low/high values, 2-bit alpha LUT entries, pre-dealpha, pre-CSC mode and coefficients including B-side coefficient banks, pre-degamma, pre-realpha, and coefficient format selection.
- `CNVC_CUR2` and `CNVC_CUR3` cursor fields. The chunk defines cursor mode, expansion, enable, pitch, update pending, stereo/2x magnify, secure, color0/color1, and floating-point scale/bias masks for cursor plane handling.
- `DSCL2` and `DSCL3` display scaler fields. The visible fields cover scaler coefficient RAM tap selection/data, scaler mode and coefficient RAM bank selection, tap counts, boundary mode, 2-tap hardcoded coefficient/sharpness controls, manual replication, horizontal and vertical luma/chroma scale ratios and init values, black color, update pending, autocal controls, overscan, OTG blanking, recout/MPC sizes, line-buffer format/partitioning/counters, scaler/LB memory power control/status, output-buffer controls, and output-buffer memory power state.
- `CM2` and `CM3` color management fields. These cover bypass/update pending, post-CSC controls and matrix coefficients, gamut remap controls and matrices, bias terms, gamma correction mode/select, gamma LUT index/data/control, RAM A and RAM B piecewise-linear region start/end/slope/base/offset/region descriptors, HDR multiplier coefficient, GAMCOR memory power control/status, dealpha, and coefficient format selection.
- `FMT0` output formatter fields. The chunk begins FMT0 clamp component lower/upper values, dynamic expansion control, format control for stereo sync, spatial dither frame counters, pixel encoding, subsampling, and CBCR reduction bypass, then defines most bit-depth/truncation/spatial and temporal dithering field shifts and masks.

Most pairs appear in the generated pattern where all shifts for a register are emitted first and all masks for the same register follow. Many fields are single-bit controls, but matrix, coefficient, LUT, region, counter, and packed low/high registers use wider masks such as `0x0000FFFFL`, `0xFFFF0000L`, `0x0003FFFFL`, `0x07FFFFFFL`, or `0xFFFFFFFFL`.

## Control Flow

There is no runtime control flow in this chunk. The macros shape later control flow indirectly when display code performs register updates:

1. DCN 3.5.1 implementation files include `dcn_3_5_1_offset.h` and this matching `dcn_3_5_1_sh_mask.h`.
2. Register table macros paste register and field names into these `__SHIFT` and `_MASK` macro names.
3. Generic register helpers use the mask and shift to construct read/modify/write values for MMIO registers.
4. The hardware block then changes behavior according to the programmed fields, for example scaler taps, color matrices, gamma LUT selection, memory power state, CRC capture, performance counter state, or output formatter dithering.

Because this file provides field metadata rather than code, any bad value compiles into otherwise normal control paths and only appears as incorrect hardware programming at runtime.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe mutable hardware state controlled elsewhere.

State affected by consumers includes:

- DPP pipe 2 and pipe 3 clock gating, soft reset, CRC state, and host read pacing.
- Pipe 2 and 3 CNVC format conversion, alpha handling, color keying, pre-CSC matrix state, pre-degamma/pre-realpha, and cursor format/color state.
- Pipe 2 and 3 DSCL coefficient RAM selection and contents, luma/chroma scale ratios, filter init positions, overscan, recout dimensions, line buffer allocation, and scaler/output-buffer low-power memory states.
- Pipe 2 and 3 CM post-CSC, gamut remap, bias, gamma correction LUT, RAM A/B PWL region programming, HDR multiplier, dealpha, and GAMCOR memory power state.
- DC performance monitor instances 11-13, including event selection, counter lifecycle state, interrupt status/ack bits, current-value reads, and report/count-off configuration.
- FMT0 clamp, dynamic expansion, pixel encoding, subsampling, truncation, and dithering state.

The state naming shows repeated per-instance blocks. `DPP_TOP2`/`CNVC_CFG2`/`DSCL2`/`CM2` and `DPP_TOP3`/`CNVC_CFG3`/`DSCL3`/`CM3` have nearly identical field layouts but target different hardware instances through corresponding offset-table entries outside this file.

## Dependencies

- Direct known includers of this generated header are `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`; it supplies the register addresses that pair with these shift/mask constants.
- Consumers rely on register-list and field-list macros such as DPP, CNVC, DSCL, CM, perfmon, and OPP field tables that use token pasting to map an abstract field name to `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Register access depends on AMD display MMIO helpers that apply masks and shifts during read/modify/write operations.
- Field semantics depend on the DCN 3.5.1 ASIC register specification or generator database. This header records numeric positions and masks but not value enumerations.

## Risks And Invariants

- Exact numeric fidelity is the central invariant. A one-bit shift or mask error can silently program the wrong field in display hardware.
- Macro spelling is part of the API. Token-pasting consumers require exact register prefixes, field names, double-underscore separators, and `_MASK`/`__SHIFT` suffixes.
- Repeated instance blocks must remain instance-correct. Copying a `DSCL2` mask into a `DSCL3` name, or vice versa, would compile but misalign the generated register tables.
- Shift and mask pairs must agree. For example, a field shifted by `0x10` should generally have a mask in the upper halfword when the field is 16 bits wide; generated consistency is required for all packed matrix, color, size, and counter fields.
- Some field names intentionally include words such as `MASK` inside the field name, producing macros like `PERFCOUNTER_OFF_MASK_MASK`; this is not a duplicate suffix error.
- Status and ack fields share tightly coupled interrupt behavior in perfmon and CRC/control registers. Wrong masks can cause stale interrupt status, failed acknowledgment, or unexpected interrupt generation.
- Power-control fields for DSCL line buffers, OBUF, and CM GAMCOR memories are hardware sequencing sensitive. Incorrect masks can force or disable memory power states on the wrong sub-block.
- The chunk is not a standalone complete header slice. It begins after earlier `DC_PERFMON11_PERFMON_CVALUE_INT_MISC` fields and ends before the rest of `FMT0_FMT_BIT_DEPTH_CONTROL` and subsequent FMT0 registers.

## Unresolved Cross-Chunk References

- Lines before 17688 contain the beginning of the `DC_PERFMON11_PERFMON_CVALUE_INT_MISC` group, including at least the missing `PERFCOUNTER_INT0_STATUS__SHIFT` field visible by pattern.
- Lines after 19906 contain the remaining `FMT0_FMT_BIT_DEPTH_CONTROL` masks, including `FMT_TEMPORAL_DITHER_RESET`, `FMT_25FRC_SEL`, `FMT_50FRC_SEL`, and `FMT_75FRC_SEL`, plus later FMT0 registers such as dither random seeds, clamp control, memory control, 422 control, and DPG0 fields.
- The corresponding register offsets and base indexes are not in this chunk; absolute MMIO addresses require `dcn_3_5_1_offset.h`.
- Value enumerations for modes such as `DSCL_MODE`, `CNVC_SURFACE_PIXEL_FORMAT`, `DPP_CRC_SRC_SEL`, `CM_GAMCOR_MODE`, `FMT_PIXEL_ENCODING`, and perfmon event selectors are not defined here.
- The generated source database and generator rules are outside this file, so the authoritative reason for field widths, reserved gaps, and per-instance duplication is external.
