# Chunk Research: chunk_8b6852a0b235_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 12642-15204

## Scope

This chunk is a generated AMD DCN 3.2.1 register shift/mask header segment. It contains no functions, structs, runtime branches, or storage definitions. Its API surface is a dense set of preprocessor constants named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The constants describe bit positions and masks for display hardware registers. The containing header is protected by `_dcn_3_2_1_SH_MASK_HEADER` and is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` together with the matching offset header.

## Exported Register Macro Surface

The line range starts in the middle of the `CM1_CM_GAMCOR_RAMB_REGION_28_29` field list, then finishes the remaining visible DPP1 color-management tail:

- `CM1_CM_GAMCOR_RAMB_REGION_28_29`, `30_31`, `32_33`: gamma-correction RAMB region LUT offset and segment-count fields.
- `CM1_CM_HDR_MULT_COEF`: HDR multiplier coefficient field.
- `CM1_CM_MEM_PWR_CTRL` and `CM1_CM_MEM_PWR_STATUS`: gamma-correction memory power force/disable/state fields.
- `CM1_CM_DEALPHA`: color-management dealpha enable/blend fields.
- `CM1_CM_COEF_FORMAT`: bias, post-CSC, and gamut-remap coefficient format fields.

The next address block is `dce_dc_dpp1_dispdec_dpp_top_dispdec`, exposing DPP top-level control for pipe/index 1:

- `DPP_TOP1_DPP_CONTROL`: DPP clock enable, multiple clock-gating disables, fine-grain clock-gating repeat disable, and test clock select.
- `DPP_TOP1_DPP_SOFT_RESET`: soft reset bits for CNVC, DSCL, CM, and OBUF.
- `DPP_TOP1_DPP_CRC_VAL_R_G`, `DPP_TOP1_DPP_CRC_VAL_B_A`, `DPP_TOP1_DPP_CRC_CTRL`: DPP CRC capture values and CRC control/source/pixel-format fields.
- `DPP_TOP1_HOST_READ_CONTROL`: host read rate control.

The chunk then defines DPP2 blocks:

- `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec`: surface pixel format, format conversion, FP bias/scale per RGB component, color keyer thresholds, alpha 2-bit LUT, pre-dealpha, pre-CSC mode and matrix coefficients, alternate pre-CSC `B` matrix coefficients, coefficient format, pre-degamma, and pre-realpha.
- `dce_dc_dpp2_dispdec_cnvc_cur_dispdec`: cursor0 enable/mode/update, cursor colors, and cursor FP scale/bias.
- `dce_dc_dpp2_dispdec_dscl_dispdec`: scaler coefficient RAM selection/data, scaler modes and taps, two-tap controls, manual replicate controls, luma/chroma horizontal and vertical scale ratios and initial phases, black color, scaler update pending, autocal, overscan, OTG blanking, recout/MPC sizes, line-buffer data/memory/counter fields, DSCL memory power controls/status, OBUF control, and OBUF memory power control.
- `dce_dc_dpp2_dispdec_cm_dispdec`: color management control, post-CSC and gamut-remap modes/matrices including alternate `B` matrices, bias fields, GAMCOR control, LUT index/data/control, RAMA and RAMB gamma-correction endpoint/slope/base/offset fields, RAMA/RAMB region descriptors for regions 0 through 33, HDR multiplier, GAMCOR memory power, dealpha, and coefficient format.
- `dce_dc_dpp2_dispdec_dpp_top_dispdec`: DPP2 top-level clock/reset/CRC/host-read fields, matching the DPP1 pattern.

The same CNVC, cursor, DSCL, CM, and DPP_TOP families are repeated for DPP3:

- `CNVC_CFG3_*` and `CNVC_CUR3_*` mirror the DPP2 converter and cursor fields.
- `DSCL3_*` mirrors the DPP2 scaler, line-buffer, OBUF, and memory power fields.
- `CM3_*` mirrors the DPP2 color-management and GAMCOR RAMA/RAMB fields.
- `DPP_TOP3_*` mirrors the DPP1/DPP2 top-level clock, reset, CRC, and host-read fields.

The final visible family enters MPC MPCC definitions:

- `dce_dc_mpc_mpcc0_dispdec`: `MPCC0_MPCC_TOP_SEL`, `BOT_SEL`, `OPP_ID`, blending control, stereo/multiplex control, update-lock selection, top/bottom gains, movable color-management location, background RGB/YCrCb components, MPCC output-gamma memory power control, and idle/busy/disabled status.
- `dce_dc_mpc_mpcc1_dispdec`: same MPCC register fields for MPCC1.
- `dce_dc_mpc_mpcc2_dispdec`: only starts in this chunk with `MPCC2_MPCC_TOP_SEL__MPCC_TOP_SEL__SHIFT`; the corresponding mask and the rest of MPCC2 continue after the chunk.

## Control Flow

There is no executable control flow in this chunk. Compile-time use is indirect:

1. The header provides constants.
2. DCN resource and block implementation files include the ASIC offset and shift/mask headers.
3. Driver helper macros such as `FN(reg_name, field_name)`, `REG_SET`, `REG_UPDATE`, and related register-access wrappers combine a register offset with these `__SHIFT` and `_MASK` constants to encode writes and decode reads.

The logical hardware sequencing implied by the macro groups is visible even though not implemented here: DPP top registers gate/reset blocks; CNVC config controls input format conversion; DSCL config controls scaling and line-buffer state; CM/GAMCOR controls color transforms and gamma LUTs; MPCC controls composition/blending after DPP output.

## State Model

This chunk does not allocate software state. It describes hardware state fields packed into 32-bit registers:

- Single-bit flags such as enable, bypass, update-pending, memory-disable, and reset bits.
- Small enumerations or selectors such as pixel format, CSC/gamut/gamma modes, coefficient RAM select, CRC source, cursor mode, MPCC mode, OPP id, and update-lock select.
- Numeric fixed-width values such as coefficients, LUT indices/data, scale ratios, phase initial values, overscan extents, sizes, background colors, gains, alpha, and memory partition counts.
- Status fields such as current modes, memory power states, line-buffer counters, update lock status, CRC pending/current values, and MPCC idle/busy/disabled.

Most field widths are evident from masks: many component coefficients are 16-bit or 18/19-bit fields, scale ratios use 27-bit masks, recout/MPC dimensions use 13 or 14 bits, and region descriptors pack two gamma regions per register with LUT offset bits at positions 0 and 16 and segment-count bits at positions 12 and 28.

## Dependencies

- The matching register address macros are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`; this chunk only supplies bit layouts.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` includes this header, so DCN 3.2.1 resource construction can bind DC display blocks to ASIC-specific register layouts.
- Downstream DPP, DSCL, CM, MPC, and hardware-sequencer code depends on exact token names generated here. The naming convention connects block instances (`CNVC_CFG2`, `DSCL3`, `MPCC1`, etc.) to generic driver macros via preprocessor token pasting.
- The values are hardware ABI data. They must match the silicon register specification and the sibling `dcn_3_2_1_offset.h` register addresses.

## Risks

- Because this is generated register metadata, a wrong shift or mask can silently program the wrong hardware bits. The highest-risk fields are packed multi-field registers such as gamma region descriptors, memory power controls, CRC control, DPP clock gating, and MPCC blending controls.
- The chunk contains repeated instance families. Copy-generation drift between instance 2 and instance 3, or between MPCC0 and MPCC1, would be hard to spot by code review and could produce per-pipe-only failures.
- The line range begins and ends inside larger macro families. Any manual analysis or merge that treats the chunk as a complete file section can miss dependencies on preceding `CM1` definitions and following `MPCC2` definitions.
- `_MASK` constants use `L`-suffixed integer literals, including high-bit masks such as `0x80000000L` and full-width masks elsewhere in the header. Consumers should continue to use the existing unsigned/register helper patterns to avoid signedness surprises on unusual build configurations.
- These macros carry no type checking. Field width, signed coefficient interpretation, enum validity, and update sequencing are enforced only by the code that uses them and by hardware behavior.

## Unresolved Cross-Chunk References

- Lines before 12642 define the start of `CM1_CM_GAMCOR_RAMB_REGION_28_29` and earlier CM1 GAMCOR RAMB/RAMA region fields. This chunk only sees the tail of region 28/29 plus regions 30/31 and 32/33.
- Lines after 15204 continue the MPCC2 register family. This chunk includes only `MPCC2_MPCC_TOP_SEL__MPCC_TOP_SEL__SHIFT`, not its mask or the rest of MPCC2 control/status fields.
- Whole-file consumers are not visible in this header chunk beyond the include relationship; actual call sites that program CNVC/DSCL/CM/MPCC registers are in display driver implementation files and should be correlated in other source-file research.
- Register semantic ranges and enumerated meanings are not defined here. They require AMD hardware register documentation or driver-side enum/value usage in adjacent implementation files.
