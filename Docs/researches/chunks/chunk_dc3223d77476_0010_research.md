# Chunk Research: chunk_dc3223d77476_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`  
Line range: 22384-24907

## Scope

This chunk is part of AMD DCN 3.0.2 generated register field metadata. It defines C preprocessor constants for bit shifts and masks, using the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

There are no functions, structs, branches, or executable control flow in this slice. Its API is the macro namespace consumed by AMDGPU display code to build and decode MMIO register values for DCN 3.0.2 display blocks.

The chunk starts in the middle of the `DC_PERFMON14_PERFMON_CNTL` register field definitions and ends in the middle of `FMT1_FMT_CLAMP_COMPONENT_G`. Adjacent chunks are required for the full per-file register-map picture.

## APIs And Register Families

### DC_PERFMON14 tail

Lines 22384-22448 finish part of the DPP4 display performance monitor instance `DC_PERFMON14`:

- `DC_PERFMON14_PERFMON_CNTL`: state, report count, count-off boolean mode, interrupt enable/status/ack.
- `DC_PERFMON14_PERFMON_CNTL2`: count-off interrupt type, performance-monitor clock enable, run-enable start/stop selectors.
- `DC_PERFMON14_PERFMON_CVALUE_INT_MISC`: interrupt status and ack bits for counters 0-7 plus high bits of the current counter value.
- `DC_PERFMON14_PERFMON_CVALUE_LOW`, `DC_PERFMON14_PERFMON_HI`, and `DC_PERFMON14_PERFMON_LOW`: low/high counter-value windows and read selector.

The earlier `DC_PERFMON14_PERFCOUNTER_*` definitions are outside this chunk, so the per-counter programming model is only partially visible here.

### DPP4 top block

Lines 22451-22513 describe `addressBlock: dce_dc_dpp4_dispdec_dpp_top_dispdec`.

Exposed registers include:

- `DPP_TOP4_DPP_CONTROL`: DPP clock enable, several DPPCLK/DISPCLK gate-disable controls, and test clock selector.
- `DPP_TOP4_DPP_SOFT_RESET`: reset bits for `CNVC`, `DSCL`, `CM`, and `OBUF`.
- `DPP_TOP4_DPP_CRC_VAL_R_G` and `DPP_TOP4_DPP_CRC_VAL_B_A`: 16-bit CRC result fields for color/alpha components.
- `DPP_TOP4_DPP_CRC_CTRL`: CRC enable/continuous/one-shot state, 4:2:0 component selection, source selection, stereo/interlace modes, pixel/cursor format selection, and CRC mask.
- `DPP_TOP4_HOST_READ_CONTROL`: host read rate control.

These macros are a hardware-facing API for controlling the DPP4 pipe top, clocking/reset behavior, and CRC capture.

### CNVC_CFG4 and cursor conversion

Lines 22516-22679 cover `addressBlock: dce_dc_dpp4_dispdec_cnvc_cfg_dispdec`.

Main API surfaces:

- Surface and format setup: `CNVC_CFG4_CNVC_SURFACE_PIXEL_FORMAT`, `CNVC_CFG4_FORMAT_CONTROL`, `CNVC_CFG4_CNVC_COEF_FORMAT`.
- Floating-point conversion coefficients: `CNVC_CFG4_FCNV_FP_BIAS_{R,G,B}` and `CNVC_CFG4_FCNV_FP_SCALE_{R,G,B}`.
- Color keying: `CNVC_CFG4_COLOR_KEYER_CONTROL`, `COLOR_KEYER_ALPHA`, `COLOR_KEYER_RED`, `COLOR_KEYER_GREEN`, `COLOR_KEYER_BLUE`.
- Alpha handling: `CNVC_CFG4_ALPHA_2BIT_LUT`, `CNVC_CFG4_PRE_DEALPHA`, `CNVC_CFG4_PRE_REALPHA`.
- Pre-color-space conversion: mode plus packed coefficient registers `CNVC_CFG4_PRE_CSC_*` and alternate bank `CNVC_CFG4_PRE_CSC_B_*`.
- Degamma enable/mode: `CNVC_CFG4_PRE_DEGAM`.

Lines 22682-22708 then cover `addressBlock: dce_dc_dpp4_dispdec_cnvc_cur_dispdec`:

- `CNVC_CUR4_CURSOR0_CONTROL`: cursor enable/expansion, mode, pitch, line-per-chunk, pattern alpha, and 2x magnification.
- `CNVC_CUR4_CURSOR0_COLOR0` and `COLOR1`: cursor palette/value registers.
- `CNVC_CUR4_CURSOR0_FP_SCALE_BIAS`: cursor floating-point bias/scale fields.

### DSCL4 scaler and line-buffer controls

Lines 22711-22945 define `addressBlock: dce_dc_dpp4_dispdec_dscl_dispdec`.

The visible scaler API includes:

- Coefficient RAM access: `DSCL4_SCL_COEF_RAM_TAP_SELECT` and `DSCL4_SCL_COEF_RAM_TAP_DATA`.
- Scaler mode and taps: `DSCL4_SCL_MODE`, `DSCL4_SCL_TAP_CONTROL`, `DSCL4_DSCL_CONTROL`, `DSCL4_DSCL_2TAP_CONTROL`.
- Manual replication and filter ratios/initial phases for luma and chroma horizontal/vertical paths: `SCL_HORZ_FILTER_*`, `SCL_VERT_FILTER_*`, and `_C` chroma variants.
- Viewport and timing-derived geometry: black color, update, autocal, overscan, OTG blank intervals, recout start/size, and MPC size.
- Line-buffer format and memory: `DSCL4_LB_DATA_FORMAT`, `DSCL4_LB_MEMORY_CTRL`, `DSCL4_LB_V_COUNTER`.
- Power state programming/status: `DSCL4_DSCL_MEM_PWR_CTRL`, `DSCL4_DSCL_MEM_PWR_STATUS`, `DSCL4_OBUF_MEM_PWR_CTRL`, and `DSCL4_OBUF_CONTROL`.

Several memory power control fields are repeated by channel or memory segment, with force, power-disable, power-state, shutdown, light-sleep, and default low-power-state fields. The corresponding status registers expose per-memory power-state bits.

### CM4 color management

Lines 22948-24518 define `addressBlock: dce_dc_dpp4_dispdec_cm_dispdec`.

This is the largest portion of the chunk and exposes color-management register fields for DPP4:

- Basic enable and post-CSC programming: `CM4_CM_CONTROL`, `CM4_CM_POST_CSC_CONTROL`, packed post-CSC coefficient registers, and alternate B-bank coefficient registers.
- Gamut remap: `CM4_CM_GAMUT_REMAP_CONTROL`, packed gamut-remap matrix coefficients, and B-bank variants.
- Bias, dealpha, coefficient format, and HDR multiplier fields.
- Gamma correction (`GAMCOR`) LUT control: enable/mode/region start, LUT index/data/control, RAM A and RAM B start/end/slope/base/offset registers, and 34-region boundary/delta fields packed as `REGION_0_1` through `REGION_32_33`.
- Blend gamma (`BLNDGAM`) LUT control with the same dual-RAM and region-register structure.
- Shaper LUT control: shaper mode, offsets, scales, LUT index/data/write-enable mask, RAM A/B start/end fields, and region definitions.
- Memory power control/status: `CM4_CM_MEM_PWR_CTRL`, `CM4_CM_MEM_PWR_STATUS`, `CM4_CM_MEM_PWR_CTRL2`, `CM4_CM_MEM_PWR_STATUS2`.
- 3D LUT programming: `CM4_CM_3DLUT_MODE`, index/data/data-30bit, read/write control, output normalization, and per-channel output offsets.
- Test/debug indexed access: `CM4_CM_TEST_DEBUG_INDEX` and `CM4_CM_TEST_DEBUG_DATA`.

The CM4 macros define both data-plane state, such as matrices and LUT entries, and control-plane state, such as LUT bank selection, update mode, power gating, and debug index selection.

### DC_PERFMON15

Lines 24521-24656 define `addressBlock: dce_dc_dpp4_dispdec_dpp_dcperfmon_dc_perfmon_dispdec` for `DC_PERFMON15`.

This is a complete local performance monitor family analogous to the `DC_PERFMON14` tail:

- `DC_PERFMON15_PERFCOUNTER_CNTL`: counter mode, event select, enable mode, clear, read/write selector, and high threshold.
- `DC_PERFMON15_PERFCOUNTER_CNTL2`: counted value type, hardware stop selectors, count-off selector, and secondary control selector.
- `DC_PERFMON15_PERFCOUNTER_STATE`: state and state-selector fields for counters 0-7.
- `DC_PERFMON15_PERFMON_CNTL` and `PERFMON_CNTL2`: monitor state, report count, count-off interrupt controls, clock enable, and run-enable selectors.
- `DC_PERFMON15_PERFMON_CVALUE_INT_MISC`, `CVALUE_LOW`, `HI`, and `LOW`: interrupt status/ack and counter-value readback fields.

### OPP0 formatter, display pattern generator, buffer, pipe, and CRC

Lines 24659-24896 cover several output-pixel-processing block families:

- `FMT0_*`: clamp lower/upper components, dynamic expansion enable/mode, formatter control for stereo sync, spatial dither frame counting, pixel encoding, subsampling mode/order, CbCr bit-reduction bypass, double-buffer pending, bit-depth truncation and spatial/temporal dithering, random seeds, clamp color format, side-by-side stereo width, 4:2:0 map memory power control, and 4:2:2 extra-pixel control.
- `DPG0_*`: display pattern generator enable/mode, dynamic range, bit depth, resolution, field polarity, ramp offsets/increments, active dimensions, colors, x-offset/segment width, and double-buffer pending status.
- `OPPBUF0_*`: active width, segmentation, overlap pixels, pixel repetition, 3D spacing/dummy data, padded pixels, and double-buffer pending state.
- `OPP_PIPE0_OPP_PIPE_CONTROL`: pipe clock enable/on status and digital bypass enable.
- `OPP_PIPE_CRC0_*`: CRC enable/continuous/stereo/interlace/pixel/source/one-shot control, CRC mask, and result registers for A/R/G/B/C channels.

These macros are for the OPP0 instance, whereas the chunk ends after introducing `FMT1`, so later OPP/FMT instances are cross-chunk.

### FMT1 beginning

Lines 24899-24907 begin `addressBlock: dce_dc_opp_fmt1_dispdec`:

- `FMT1_FMT_CLAMP_COMPONENT_R` is complete, defining lower and upper R clamp fields.
- `FMT1_FMT_CLAMP_COMPONENT_G` begins with the shift definitions for lower/upper G fields but its masks and following FMT1 registers are outside this chunk.

## Control Flow And State

There is no runtime control flow in this header slice. The implied control flow exists in consumers:

1. Select the right register address from matching DCN 3.0.2 offset/header files.
2. Compose a value using the `*_MASK` and `*__SHIFT` macros.
3. Read or write MMIO registers through AMDGPU display register helpers.
4. Poll status or pending fields for completion where hardware requires it.

State represented by this chunk includes:

- DPP4 clock/reset state.
- CNVC4 format, alpha, color key, cursor, and pre-CSC state.
- DSCL4 scaler geometry, coefficient RAM, line-buffer format, and memory power state.
- CM4 color matrices, gamma/blend/shaper LUT banks, 3D LUT state, and memory power state.
- DPP4 perfmon instances 14/15 counter state and interrupt state.
- OPP0 formatter/dither/clamp state, display pattern generator state, output buffer state, pipe clock/bypass state, and OPP pipe CRC state.

Several fields explicitly expose hardware-pending or status state, including CRC one-shot pending, double-buffer update pending, memory power status, counter interrupt status/ack, and clock-on status.

## Dependencies

Primary dependencies are generated AMD ASIC register headers and the display driver register-access layer:

- This file is included by DCN 3.0.2 display resource code, visible at `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c`.
- Address and base-index definitions must come from companion DCN/DPCS offset headers; this chunk only supplies field shifts and masks.
- Consumers usually combine these macros with register helper macros and block-specific register lists in the AMD display codebase.
- The macro names assume DCN 3.0.2 register naming and instance numbering; using them with another ASIC's offsets can silently program the wrong field.

## Risks

- Generated-header drift: shift/mask values must match the hardware register specification exactly. A one-bit error can corrupt unrelated fields.
- Partial-register writes: consumers must preserve unrelated bits when updating packed registers unless a full-register write is intentional.
- Indexed LUT/debug access: LUT index/data and test-debug index/data pairs require ordered access. Incorrect ordering can write or read the wrong entry.
- Banked LUT programming: `RAMA`/`RAMB` and update/pending fields imply synchronization requirements that are not encoded in these macros.
- Power-control fields can affect multiple internal memories. Incorrect force/disable/default-state programming can cause display corruption or hangs.
- Status and ack fields share registers in perfmon and CRC areas; write semantics must be checked in hardware documentation or existing helper code.
- The chunk begins and ends mid-family, so any automated analysis that treats it as a complete register block will miss surrounding fields.

## Unresolved Cross-Chunk References

- `DC_PERFMON14_PERFMON_CNTL` starts before line 22384; its comment header and initial field definitions are in the previous chunk.
- Earlier `DC_PERFMON14_PERFCOUNTER_*` definitions are outside this chunk.
- `FMT1_FMT_CLAMP_COMPONENT_G` is incomplete at line 24907; masks and the rest of FMT1 continue in the next chunk.
- The source file's include guard, generation metadata, and broader DCN 3.0.2 register taxonomy are outside this line range.
- Register address macros for these field definitions are not present in this chunk and must be resolved from companion offset headers.
- Semantic enumerations for field values, such as formatter pixel encoding modes, scaler modes, LUT modes, and perfmon event selections, are not defined here.
