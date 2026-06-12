# Chunk Research: chunk_c4f395c0c35a_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 9908-12420

## Scope

This chunk is a contiguous slice of the generated AMD DCN 3.0.3 register shift/mask header. It is not executable C; its API is a set of preprocessor constants with the generated contract:

`<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`

The range starts on the final mask line for `CM0_CM_GAMCOR_RAMA_REGION_14_15`, covers the tail of DPP0 color-management metadata, all visible `DC_PERFMON7`, and the start of DPP1 display-pipe metadata through most of `CM1_CM_GAMCOR_RAMB_REGION_32_33`. The range ends before the final masks for that register group and before the following `CM1_CM_BLNDGAM_*` block.

## APIs And Data Contracts

- `CM0_CM_GAMCOR_RAMA_*` and `CM0_CM_GAMCOR_RAMB_*` macros describe DPP0 gamma-correction RAM A/B region programming. Visible fields cover exponential region LUT offsets, segment counts, per-channel start/end/base/slope controls, and per-channel offsets.
- `CM0_CM_BLNDGAM_*` macros describe DPP0 blend-gamma control, LUT index/data/control, RAM A/B region setup, per-channel offsets, and the same paired-region encoding used by gamma correction.
- `CM0_CM_HDR_MULT_COEF`, `CM0_CM_DEALPHA`, `CM0_CM_COEF_FORMAT`, and `CM0_CM_CONTROL`-adjacent macros provide smaller color-management controls for HDR multiplier, dealpha behavior, coefficient formatting, and debug indexing.
- `CM0_CM_SHAPER_*` macros describe DPP0 shaper LUT programming: control/status/current mode fields, per-channel offsets and scales, LUT index/data/write mask fields, and RAM A/B start/end/region tables.
- `CM0_CM_MEM_PWR_CTRL`, `CM0_CM_MEM_PWR_STATUS`, `CM0_CM_MEM_PWR_CTRL2`, and `CM0_CM_MEM_PWR_STATUS2` expose memory power force/disable/state fields for gamma-correction, blend-gamma, shaper, and 3D LUT memories.
- `CM0_CM_3DLUT_*` macros describe the DPP0 3D LUT interface: mode, bank selection/current state, index/data access, 30-bit data packing, read/write controls, output normalization factors, and per-channel output offsets.
- `DC_PERFMON7_*` macros describe a display performance monitor instance: counter select and state fields for counters 0-7, global perfmon enable/clear/run/clock controls, interrupt status/ack bits, and high/low counter readback fields.
- `DPP_TOP1_*` macros introduce DPP1 top-level control: DPP clock enable, DPP/DISP clock gate disable fields, soft resets for CNVC/DSCL/CM/OBUF, CRC readback/control fields, and host-read rate control.
- `CNVC_CFG1_*` and `CNVC_CUR1_*` macros describe DPP1 input conversion and cursor-color metadata: surface pixel format, alpha-plane enable, format expansion/conversion/bypass/clamp, floating-point scale/bias, color keyer fields, alpha LUT fields, pre-dealpha, pre-realphabet, pre-degamma, and pre-CSC matrix fields.
- `DSCL1_*` macros describe DPP1 scaler state: coefficient RAM tap selection/data, DSCL mode, tap counts, 2-tap controls, manual replicate factors, horizontal/vertical luma/chroma scale ratios and init phases, black color, update/autocal state, overscan, OTG blank windows, recout/MPC geometry, line-buffer format/memory controls, vertical counters, DSCL/LB/LUT memory power controls/status, and OBUF controls.
- `CM1_CM_*` macros begin DPP1 color-management metadata: CM bypass/update state, post-CSC matrices, gamut-remap matrices, CM bias, gamma-correction control/LUT/RAM A/B tables, and gamma-correction memory programming through the partial `CM1_CM_GAMCOR_RAMB_REGION_32_33` group.

These constants are data consumed by register-list and field-list macros in the display driver. They only become a usable register API when paired with matching offsets from `dcn_3_0_3_offset.h`.

## Control Flow And Structure

There is no runtime control flow in this generated header. The meaningful structure is ordered hardware block metadata:

- Lines 9908-10208 finish DPP0 gamma-correction RAM A/B metadata visible from the previous chunk.
- Lines 10209-10674 cover DPP0 blend-gamma control, LUT access, RAM A/B region metadata, and related per-channel curve programming fields.
- Lines 10675-11178 cover DPP0 miscellaneous CM controls, shaper LUT/RAM A/B programming, memory power controls/status, 3D LUT programming, and CM debug access.
- Lines 11179-11316 define the `DC_PERFMON7` block.
- Lines 11317-11381 define DPP1 top-level clock/reset/CRC/host-read fields.
- Lines 11382-11576 define DPP1 CNVC config and cursor color registers.
- Lines 11577-11813 define DPP1 DSCL scaler, line-buffer, memory-power, and output-buffer fields.
- Lines 11814-12420 define the start of DPP1 CM fields through a split gamma-correction RAM B region group.

The repeated region-control pattern is central: many registers encode two regions per 32-bit word. For region registers, low bits hold even-region LUT offset and segment count, while upper bits hold odd-region LUT offset and segment count. Higher-level code can iterate adjacent register addresses and use the same field semantics across RAM A/B and across DPP instances.

## State And Invariants

- Every hardware field is normally represented as a shift constant and a mask constant. Chunk boundaries violate that local completeness at both ends: line 9908 is only a trailing mask for `CM0_CM_GAMCOR_RAMA_REGION_14_15`, and line 12420 is only the first mask in `CM1_CM_GAMCOR_RAMB_REGION_32_33`.
- Masks are 32-bit constants with an `L` suffix; shifts are hexadecimal bit offsets. Field width is implied by the mask.
- Gamma, blend-gamma, and shaper region tables use a consistent four-field layout: region N LUT offset at shift `0x0`, region N segment count at `0xc`, region N+1 LUT offset at `0x10`, and region N+1 segment count at `0x1c`, with masks `0x000001FF`, `0x00007000`, `0x01FF0000`, and `0x70000000`.
- Per-channel curve endpoints are split by color channel (`_B`, `_G`, `_R`) and by semantic value: start, start segment, start slope, start base, end base, end value, end slope, and offset.
- LUT programming state is double-buffered in several places. `*_SELECT`, `*_SELECT_CURRENT`, RAM A/B register families, LUT host selection, write masks, index, and data fields together define which bank is being written and which bank is active.
- Status/current fields such as `CM_GAMCOR_MODE_CURRENT`, `CM_SHAPER_MODE_CURRENT`, `CM_POST_CSC_MODE_CURRENT`, memory power state fields, perfmon interrupt status fields, and scaler update pending fields represent hardware state and are not simple software-owned storage.
- DPP1 blocks mirror DPP0 naming with an instance number in the register prefix (`DPP_TOP1`, `CNVC_CFG1`, `DSCL1`, `CM1`). Driver tables rely on this naming regularity to use common DPP code for different instances.

## Dependencies

- The primary local dependency is the matching address header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h`; this chunk only defines field shifts and masks, not register addresses.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.c` includes `dcn_3_0_3_sh_mask.h` and builds DCN 3.0.3 DPP register, shift, and mask tables using `DPP_REG_LIST_DCN30(id)` plus `DPP_REG_LIST_SH_MASK_DCN30(__SHIFT)` and `DPP_REG_LIST_SH_MASK_DCN30(_MASK)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp.h` names the register-list and field-list macros that select these generated constants for CM, CNVC, DSCL, and DPP_TOP programming.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp_cm.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_cm_common.c` contain the runtime register operations that use these fields with `REG_SET`, `REG_SET_2`, `REG_SET_4`, `REG_UPDATE`, `REG_GET`, and `REG_WAIT`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_ipp.h` supplies older/common IPP/CNVC register-list patterns that match the `CNVC_CFG*` and `CNVC_CUR*` portions of this chunk.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn303.c` also includes the DCN 3.0.3 offset and shift/mask headers, though this visible chunk is mostly DPP/CM/DSCL metadata rather than DMUB register metadata.
- Semantic values for pixel formats, transfer functions, CSC/gamut matrix modes, LUT modes, scaler modes, color-key behavior, memory-power policies, and perfmon event selection are external to this generated header.

## Risks

- Boundary risk: the first and last register groups are incomplete inside this chunk. A per-file merger must combine adjacent chunk reports before validating shift/mask pairing for `CM0_CM_GAMCOR_RAMA_REGION_14_15` and `CM1_CM_GAMCOR_RAMB_REGION_32_33`.
- Generated-header drift risk: these constants are hardware ABI data. A wrong mask or shift can compile cleanly while silently programming an adjacent hardware field.
- Instance-copy risk: DPP0 and DPP1 blocks are intentionally repetitive. Generator or manual copy errors are hard to detect because names differ mainly by instance prefix.
- Region-table risk: curve code iterates through sequential region registers. Missing or mismatched region start/end addresses or masks can corrupt LUT segmentation across many regions, not just one field.
- Bank-selection risk: gamma, blend-gamma, shaper, and 3D LUT programming relies on RAM A/B selection and current-state fields. Incorrect masks can cause writes to the active bank or leave software reading stale current-state bits.
- Memory-power sequencing risk: power force/disable/state fields for CM, DSCL, LB, LUT, and OBUF memory interact with `REG_WAIT` and deferred register writes in runtime code. Bad metadata can hang waits or access powered-down memory.
- Scaler geometry risk: DSCL ratios, init phases, taps, recout sizes, overscan, blanking, and line-buffer partition fields jointly define image sampling. Mask errors here can produce visible corruption rather than a clean failure.
- Perfmon latch/ack risk: `DC_PERFMON7` has status and ack bits packed near counter-value fields. Read/modify/write mistakes can clear interrupts or read the wrong counter lane.

## Unresolved Cross-Chunk References

- The shift definitions and earlier masks for `CM0_CM_GAMCOR_RAMA_REGION_14_15` are in the previous chunk; this chunk starts with only its final `REGION15_NUM_SEGMENTS_MASK`.
- The final masks for `CM1_CM_GAMCOR_RAMB_REGION_32_33` and the following `CM1_CM_BLNDGAM_*` block are in the next chunk.
- Earlier DPP0 CM setup before `CM0_CM_GAMCOR_RAMA_REGION_14_15`, including the beginning of the `CM0_CM_GAMCOR_RAMA_*` table and upstream CM control fields, is outside this range.
- Later DPP1 blend-gamma, shaper, memory power, 3D LUT, and any following DPP1/DC_PERFMON blocks are outside this range.
- Register offsets, generated source database provenance, enum values, and the runtime sequencing rules for programming color pipelines, scaler state, memory power, and perfmon counters are external to this chunk.
