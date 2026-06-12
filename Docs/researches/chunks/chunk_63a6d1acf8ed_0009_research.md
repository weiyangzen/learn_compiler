# Chunk Research: chunk_63a6d1acf8ed_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 19939-22457

## Scope

This chunk is a middle slice of the generated DCN 3.1.6 ASIC register shift/mask header. It contains only preprocessor definitions and address-block comments: no functions, structs, enums, storage definitions, or executable C logic are present.

The range starts at the beginning of `CM2_CM_BLNDGAM_RAMA_START_CNTL_B`, after the `CM2_CM_BLNDGAM_CONTROL`, `CM2_CM_BLNDGAM_LUT_INDEX`, `CM2_CM_BLNDGAM_LUT_DATA`, and `CM2_CM_BLNDGAM_LUT_CONTROL` register field definitions that immediately precede this chunk. It then completes the tail of DPP2 color-management mask definitions, covers DPP2 top-level and performance-monitor masks, covers DPP3 converter/scaler masks, and enters DPP3 color-management masks. The range ends inside the `CM3_CM_BLNDGAM_RAMB_REGION_4_5` register group, after the region-5 LUT offset mask but before the region-5 segment-count mask.

## APIs And Data Defined

- The chunk defines generated `#define` constants in the canonical `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` form. The values are bit positions and hexadecimal masks, generally for 32-bit MMIO register fields.
- The first large group continues `CM2` DPP2 color-management blend-gamma definitions:
  - `CM2_CM_BLNDGAM_RAMA_*` and `CM2_CM_BLNDGAM_RAMB_*` define channel-specific blue/green/red start, start-segment, start-slope, start-base, end-base, end, end-slope, offset, and piecewise-linear region table fields for RAM A and RAM B.
  - Region registers are paired as `REGION_0_1` through `REGION_32_33`; each pair carries low-region and high-region LUT offset fields plus segment-count fields. The repeated mask pattern is `0x000001FFL` and `0x01FF0000L` for LUT offsets, plus `0x00007000L` and `0x70000000L` for segment counts.
- The chunk then defines other `CM2` color-management and LUT blocks:
  - `CM2_CM_HDR_MULT_COEF`, `CM2_CM_DEALPHA`, and `CM2_CM_COEF_FORMAT`.
  - `CM2_CM_MEM_PWR_CTRL`, `CM2_CM_MEM_PWR_STATUS`, `CM2_CM_MEM_PWR_CTRL2`, and `CM2_CM_MEM_PWR_STATUS2` for GAMCOR, BLNDGAM, SHAPER, and HDR 3D LUT memory power control/status.
  - `CM2_CM_SHAPER_*` for shaper LUT mode/current mode, per-channel offsets/scales, LUT index/data/write-enable controls, RAM A/B start/end and 34-region PWL table definitions.
  - `CM2_CM_3DLUT_*` for 3D LUT mode/size/current mode, index, 16-bit pair data, 30-bit data, read/write control, output normalization factor, and per-channel output offset/scale.
  - `CM2_CM_TEST_DEBUG_INDEX` and `CM2_CM_TEST_DEBUG_DATA` for color-management test/debug access.
- The `addressBlock: dce_dc_dpp2_dispdec_dpp_top_dispdec` section defines DPP2 top-level control fields:
  - `DPP_TOP2_DPP_CONTROL` exposes clock enable, clock-gating disable bits, display clock gating, and test clock selection.
  - `DPP_TOP2_DPP_SOFT_RESET` exposes soft-reset bits for CNVC, DSCL, CM, and OBUF subblocks.
  - `DPP_TOP2_DPP_CRC_VAL_R_G`, `DPP_TOP2_DPP_CRC_VAL_B_A`, and `DPP_TOP2_DPP_CRC_CTRL` define DPP CRC values, enable modes, source/pixel/cursor/interlace/stereo selections, one-shot status, and mask fields.
  - `DPP_TOP2_HOST_READ_CONTROL` defines host-read rate control.
- The `addressBlock: dce_dc_dpp2_dispdec_dpp_dcperfmon_dc_perfmon_dispdec` section defines DPP2 performance-monitor fields:
  - `DC_PERFMON13_PERFCOUNTER_CNTL`, `CNTL2`, and `STATE` select events, counted value sources, increment modes, hardware control/stop/start selections, run/interrupt behavior, active status, and state selectors for counters 0-7.
  - `DC_PERFMON13_PERFMON_CNTL`, `CNTL2`, `CVALUE_INT_MISC`, `CVALUE_LOW`, `HI`, and `LOW` define report state/count, count-off interrupt configuration/status/ack fields, clock/run controls, high/low counter value fields, and interrupt bits/acks for counters.
- The `addressBlock: dce_dc_dpp3_dispdec_cnvc_cfg_dispdec` section defines DPP3 converter configuration fields:
  - `CNVC_CFG3_CNVC_SURFACE_PIXEL_FORMAT` and `CNVC_CFG3_FORMAT_CONTROL` cover pixel format, alpha/format expansion, clamp controls, dithering, truncation, bit-depth selection, and output pixel depth.
  - `CNVC_CFG3_FCNV_FP_BIAS_*` and `CNVC_CFG3_FCNV_FP_SCALE_*` expose floating-point conversion bias/scale values for R/G/B.
  - `CNVC_CFG3_COLOR_KEYER_*`, `ALPHA_2BIT_LUT`, `PRE_DEALPHA`, `PRE_DEGAM`, and `PRE_REALPHA` define keyer enable/replace/compare values, alpha lookup fields, and pre-processing alpha/gamma controls.
  - `CNVC_CFG3_PRE_CSC_*` and `CNVC_CFG3_PRE_CSC_B_*` provide main and alternate pre-CSC matrix coefficient fields, while `CNVC_CFG3_CNVC_COEF_FORMAT` selects coefficient format.
- The `addressBlock: dce_dc_dpp3_dispdec_cnvc_cur_dispdec` section defines cursor0 fields for DPP3:
  - `CNVC_CUR3_CURSOR0_CONTROL` includes cursor enable, mode, 2x magnification, pitch, line-per-chunk, and viewport clamp fields.
  - `CNVC_CUR3_CURSOR0_COLOR0`, `COLOR1`, and `FP_SCALE_BIAS` expose cursor palette colors and floating-point scale/bias.
- The `addressBlock: dce_dc_dpp3_dispdec_dscl_dispdec` section defines DPP3 scaler and line-buffer fields:
  - Coefficient RAM controls: `DSCL3_SCL_COEF_RAM_TAP_SELECT` and `DSCL3_SCL_COEF_RAM_TAP_DATA`.
  - Scaler mode/tap/update controls: `DSCL3_SCL_MODE`, `SCL_TAP_CONTROL`, `DSCL_CONTROL`, `DSCL_2TAP_CONTROL`, `SCL_MANUAL_REPLICATE_CONTROL`, `DSCL_UPDATE`, and `DSCL_AUTOCAL`.
  - Horizontal/vertical scale ratios and initial phases for luma and chroma, including bottom-field variants.
  - Black color, extended overscan, OTG blanking, recout start/size, MPC size, line-buffer data format, line-buffer memory configuration, vertical counters, DSCL memory power control/status, and OBUF control/power fields.
- The `addressBlock: dce_dc_dpp3_dispdec_cm_dispdec` section starts DPP3 color management:
  - `CM3_CM_CONTROL` exposes CM bypass and update-pending.
  - `CM3_CM_POST_CSC_*` and `CM3_CM_POST_CSC_B_*` define two banks of post-CSC matrix coefficient fields and mode/current-mode controls.
  - `CM3_CM_GAMUT_REMAP_*` and `CM3_CM_GAMUT_REMAP_B_*` define two banks of gamut-remap matrix coefficient fields and mode/current-mode controls.
  - `CM3_CM_BIAS_CR_R` and `CM3_CM_BIAS_Y_G_CB_B` define bias fields.
  - `CM3_CM_GAMCOR_CONTROL`, LUT index/data/control, RAM A/B start/end/offset, and regions `0_1` through `32_33` mirror the gamma-correction PWL table layout used by earlier CM blocks.
  - `CM3_CM_BLNDGAM_CONTROL`, LUT index/data/control, RAM A regions `0_1` through `32_33`, and RAM B start/end/offset plus initial regions are present. The RAM B region list is incomplete at this chunk boundary.

## Control Flow

There is no local runtime control flow. The effective control flow is external: AMD display-driver code includes this generated header with matching register-address headers and uses these macros in register read/modify/write helpers. The helpers use each `__SHIFT` and `_MASK` pair to pack values into, or extract values from, hardware MMIO registers.

The visible macro order follows hardware address-block/register ordering rather than executable sequencing. It does, however, imply programming domains that runtime code must sequence correctly: color-management LUT programming, memory power transitions, DPP reset/clock/CRC setup, performance-counter control, converter format setup, scaler programming, and DPP3 color-management configuration.

## State And Data Effects

- The chunk itself has no mutable C state and emits no objects into the final binary beyond preprocessor constants.
- When consumed by register-write helpers, the constants can affect hardware state in DPP2 and DPP3 display pipelines.
- `CM2_CM_BLNDGAM_*`, `CM2_CM_SHAPER_*`, `CM2_CM_3DLUT_*`, `CM3_CM_GAMCOR_*`, and `CM3_CM_BLNDGAM_*` fields affect color pipeline behavior, LUT bank selection, PWL segment layout, offsets, slopes, color-channel write masks, and current/active mode reporting.
- CM and DSCL memory power fields indirectly affect hardware SRAM blocks. Incorrect mask/shift use can power down a needed LUT/line-buffer memory or misread its state.
- DPP top fields affect clock gating, soft reset, CRC generation, and host-read throttling.
- Performance-monitor fields affect counter selection, run/stop conditions, interrupt enables/status/acks, and sampled counter values.
- Converter, cursor, scaler, line-buffer, and OBUF fields affect pixel format conversion, pre-CSC/dealpha/degamma/realpha stages, cursor composition, scaling filters/phases, viewport/overscan/recout geometry, line-buffer partitioning, and output buffering.

## Dependencies

- These macros depend on the rest of `dcn_3_1_6_sh_mask.h` for adjacent register groups and for the file-level include guard. The include guard and license/header context are outside this range.
- They are meaningful only when paired with the matching DCN 3.1.6 register address definitions, normally in neighboring `dcn_3_1_6_*` ASIC register headers. This chunk does not define MMIO offsets.
- Consumers depend on AMD display register-helper conventions that expect generated field macro names in this exact shape, typically via `REG_SET`, `REG_UPDATE`, `REG_GET`, or generated register-list structures.
- The DPP instance prefixes matter. This range spans DPP2-related `CM2`, `DPP_TOP2`, and `DC_PERFMON13` definitions, then DPP3-related `CNVC_CFG3`, `CNVC_CUR3`, `DSCL3`, and `CM3` definitions. Cross-instance copy/paste or generator errors would not be caught locally by C type checking.
- The color PWL and LUT macro families implicitly depend on matching driver code understanding bank selection, active/current status fields, LUT index ranges, color-channel write masks, and the packed region-pair layout.
- The generated constants use `L`-suffixed hexadecimal masks, including high-bit masks such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`; consumers and tooling must preserve those literal values.

## Risks And Invariants

- Chunk-boundary risk at the start: line 19939 begins after the `CM2_CM_BLNDGAM_*` control/LUT access registers. A reader that only sees this chunk gets the PWL RAM table fields but not the control fields that select blend-gamma mode, active bank, host access, or LUT read/write behavior.
- Chunk-boundary risk at the end: line 22457 stops before `CM3_CM_BLNDGAM_RAMB_REGION_4_5__CM_BLNDGAM_RAMB_EXP_REGION5_NUM_SEGMENTS_MASK` and before RAM B regions `6_7` through `32_33`. The final `CM3_CM_BLNDGAM_RAMB_REGION_4_5` register group is therefore incomplete in this chunk.
- The main invariant is field/mask alignment. Every field mask must correspond to its shift and width. A wrong mask in this header can silently corrupt neighboring hardware fields during read/modify/write sequences.
- The PWL region-pair macros have highly repetitive naming and bit layouts. This is a generation-sensitive area where one off-by-one region number, channel suffix, or RAM A/B prefix would compile cleanly but program the wrong hardware field.
- Start/end PWL controls use different packing layouts across related blocks. Blend-gamma RAM A/B end controls split base into `END_CNTL1_*` and end/slope into `END_CNTL2_*`, while shaper RAM end controls pack end and base in one register. Consumers must not assume one common structure for all PWL tables.
- Many state fields are status or current-mode fields rather than command fields, for example `*_MODE_CURRENT`, memory power state fields, update-pending bits, CRC one-shot pending, performance-counter active/state, and interrupt status bits. Treating status masks as writable controls can cause incorrect register programming.
- Several fields operate on interrupt acknowledgments or power/reset controls. A bad mask or broad write can acknowledge performance interrupts unintentionally, leave a subblock in reset, disable clocks, or force memory power states.
- Macro names are globally visible after inclusion. If multiple ASIC-generation mask headers are included together, duplicate or similar generated names can collide or create ambiguous review surfaces unless the existing build structure keeps generation headers isolated.

## Unresolved Cross-Chunk References

- The preceding `CM2_CM_BLNDGAM_CONTROL`, `CM2_CM_BLNDGAM_LUT_INDEX`, `CM2_CM_BLNDGAM_LUT_DATA`, and `CM2_CM_BLNDGAM_LUT_CONTROL` definitions are outside this chunk but are needed to understand how the opening RAM A/B region data is selected and loaded.
- The continuation of `CM3_CM_BLNDGAM_RAMB_REGION_4_5` and the remaining `CM3_CM_BLNDGAM_RAMB_REGION_*` groups are after this chunk.
- The full DPP2 color-management context before `CM2_CM_BLNDGAM_RAMA_*` is outside the range, including earlier CM2 post-CSC, gamut, bias, and gamma-correction definitions.
- The remaining DPP3 color-management definitions after the partial blend-gamma RAM B group are outside the range, so this chunk cannot describe the complete DPP3 CM register set.
- Matching register address macros and generated register tables are not in this chunk; mapping a field to an actual MMIO offset requires those other generated headers.
- Runtime programming sequences and validation are outside this file. This chunk identifies masks and shifts but cannot prove which fields are read-only, write-one-to-clear, double-buffered, or ordered by hardware requirements.
