# Chunk Research: chunk_7e758aee9552_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`  
Line range: 22081-24594

## Scope

This chunk is a generated AMD DCN 3.1.4 register shift/mask header slice. It contains only C preprocessor constants and register/address-block comments. There are no functions, structs, enums, local variables, branches, loops, or runtime statements.

The exported constants define bit offsets (`__SHIFT`) and bit masks (`_MASK`) for parts of DPP0 and DPP1 display pipeline blocks. The chunk starts in the middle of `CM0_CM_GAMCOR_RAMB_REGION_26_27`, covers the tail of DPP0 color-management gamma/shaper/3DLUT definitions, then covers DPP0 perfmon instance 10, DPP1 top/CNVC/cursor/scaler blocks, and much of DPP1 color management. It ends in the middle of `CM1_CM_BLNDGAM_RAMB_START_BASE_CNTL_G`.

## APIs And Exports

The API surface is preprocessor-only:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field's register mask.

Major exported register families in this chunk:

- `CM0_CM_GAMCOR_RAMB_REGION_*`: tail of DPP0 gamma-correction RAM B region map, including the last masks for region pair `26_27` and complete region pairs `28_29`, `30_31`, and `32_33`.
- `CM0_CM_BLNDGAM_*`: DPP0 blend gamma control, LUT index/data/control, RAM A and RAM B start/slope/base/end/offset registers, and region-pair maps for regions `0_1` through `32_33`.
- `CM0_CM_HDR_MULT_COEF`, `CM0_CM_MEM_PWR_CTRL`, `CM0_CM_MEM_PWR_STATUS`, `CM0_CM_DEALPHA`, and `CM0_CM_COEF_FORMAT`: DPP0 HDR multiplier, gamma/blend-gamma memory power force/disable/status, dealpha enable/blend mode, and coefficient format fields.
- `CM0_CM_SHAPER_*`: DPP0 shaper LUT control/data/write-enable, per-channel offsets/scales, RAM A/RAM B start and end controls, and region-pair maps for regions `0_1` through `32_33`.
- `CM0_CM_MEM_PWR_CTRL2`, `CM0_CM_MEM_PWR_STATUS2`, and `CM0_CM_3DLUT_*`: DPP0 shaper and HDR 3D LUT memory power controls/status plus 3D LUT mode, index, data, 30-bit data, read/write control, output normalization, per-channel output offsets/scales, and test debug index/data.
- `DC_PERFMON10_*`: DPP0 performance monitor counter controls, counter state, perfmon global control, interrupt/status/ack fields, high/low compare or readback fields, and current counter value fields.
- `DPP_TOP1_*`: DPP1 clock enable/gating, soft reset controls for CNVC/DSCL/CM/OBUF, CRC value/control, and host read rate.
- `CNVC_CFG1_*` and `CNVC_CUR1_*`: DPP1 converter surface format, format expansion/conversion/bypass/clamp/crossbar/update-pending controls, floating-point bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC matrices, pre-degamma/pre-realpha, and cursor enable/mode/color/scale-bias fields.
- `DSCL1_*`: DPP1 scaler coefficient RAM select/data, scaler mode and taps, two-tap/manual replicate controls, horizontal/vertical ratios and initial phases, black color, update/autocal, overscan, OTG blanking, recout/MPC sizes, line-buffer data format/partitioning/counters, DSCL memory power control/status, OBUF control, and OBUF memory power state.
- `CM1_CM_*`: DPP1 color-management control, post-CSC matrices, gamut-remap matrices, bias, gamma-correction control/LUT/RAM A/RAM B region maps, blend-gamma control/LUT/RAM A region maps, and the beginning of blend-gamma RAM B start/base controls.

Common field layouts repeat across these families:

- RAM region-pair registers pack two regions with LUT offset fields at shifts `0x0` and `0x10`, and segment-count fields at shifts `0xc` and `0x1c`.
- Many coefficient and coordinate registers pack two 16-bit fields at shifts `0x0` and `0x10`.
- Per-channel color registers repeat for `R`, `G`, and `B`, or for color aliases such as `CR_R`, `Y_G`, and `CB_B`.
- Memory power controls use paired force/disable fields and corresponding state fields.

## Control Flow

There is no executable control flow. The only ordering is declarative:

- Register comments group related `#define` constants.
- `addressBlock` comments mark transitions between generated hardware blocks.
- For most registers, all shift macros are emitted before the corresponding mask macros.
- Hardware instances are encoded in names, for example `CM0`, `DC_PERFMON10`, `DPP_TOP1`, `CNVC_CFG1`, `DSCL1`, and `CM1`.

Runtime behavior is external. Driver code including this header uses these macros with companion register-address definitions and MMIO helper macros/functions to pack values into registers, extract values from register reads, poll state fields, or program LUT/register sequences.

## State Model

This chunk describes hardware register state, not software-owned memory.

The represented state includes:

- DPP0 color pipeline state for blend gamma, shaper LUTs, gamma RAM A/B region geometry, HDR multiplier, coefficient formats, dealpha behavior, 3D LUT contents/mode, output normalization/scaling, debug access, and CM memory power state.
- DPP0 performance-monitor state for event selection, counter increment/run/interrupt modes, counter state for eight counters, current values, threshold/high-low values, and interrupt status/acknowledge bits.
- DPP1 top-level pipeline state for clocks, resets, CRC configuration/results, and host read throttling.
- DPP1 converter and cursor state for pixel format, alpha handling, channel crossbar, color keying, pre-CSC matrices, pre-degamma/pre-realpha, cursor mode, cursor colors, and cursor scaling/bias.
- DPP1 scaler and buffer state for coefficient RAM programming, scaling modes/taps/ratios/phases, viewport/recout/MPC sizing, line-buffer partitioning/counters, DSCL memory power, and OBUF control/power.
- DPP1 color-management state for post-CSC, gamut remap, bias, gamma correction RAM A/B region maps, blend-gamma RAM A region maps, and partial blend-gamma RAM B setup.

The constants do not encode reset values, access permissions, write-one-to-clear behavior, timing constraints, or whether a field is latched/current/pending beyond field names such as `*_CURRENT`, `*_UPDATE_PENDING`, `*_STATUS`, and `*_ACK`.

## Dependencies

Direct dependencies are include-time and generated-header conventions:

- Consumers need C preprocessor support for `#define`.
- Consumers must include this header before referencing these macro names.
- Consumers need companion DCN 3.1.4 register offset/address headers because this chunk provides masks and shifts only.
- Consumers need AMDGPU/DC register access helpers that apply shifts and masks consistently.
- Correctness depends on the hardware register specification and generator that produced `dcn_3_1_4_sh_mask.h`; this chunk alone cannot validate whether a field is writable, readable, reserved, or side-effecting.

There are no local includes, type dependencies, or function dependencies inside this line range.

## Risks And Fragility

- Boundary incompleteness: lines 22081-22083 contain only the final masks for `CM0_CM_GAMCOR_RAMB_REGION_26_27`; its comment and shift macros are in the previous chunk.
- Boundary incompleteness: line 24594 contains only the shift macro for `CM1_CM_BLNDGAM_RAMB_START_BASE_CNTL_G`; its mask and subsequent RAM B base/end/offset/region definitions are in the next chunk.
- Mask/shift coupling is implicit. A consumer using a mask from this chunk with a shift from another hardware generation, DPP instance, or adjacent register can silently corrupt adjacent fields.
- The file is highly repetitive and generated. Single-symbol generation mistakes are hard to detect visually because DPP0/DPP1, RAM A/RAM B, and channel variants intentionally look nearly identical.
- Several masks use high bits or all bits, such as `0x80000000L`, `0xE0000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL`. Consumers should treat these as unsigned register masks to avoid signed `long` surprises in arithmetic or comparisons.
- Status/ack/pending and memory-power fields can have hardware side effects or timing requirements. The header does not distinguish safe read-modify-write fields from latched, read-only, write-one-to-clear, or sequencing-sensitive fields.
- LUT programming fields such as index/data/write-enable and RAM selection fields imply ordered programming sequences, but this header exposes only bit positions. Incorrect sequencing must be guarded by higher-level driver code.
- Cross-instance assumptions are risky: equivalent-looking `CM0_*` and `CM1_*` fields may share layouts but still require the matching instance register address and pipeline context.

## Unresolved Cross-Chunk References

- Previous chunk: the full `CM0_CM_GAMCOR_RAMB_REGION_26_27` definition is incomplete here; the region comment, all shift macros, and the `REGION26_LUT_OFFSET_MASK` are before line 22081.
- Previous chunk: earlier DPP0 `CM0_CM_GAMCOR_RAMA_*` and most `CM0_CM_GAMCOR_RAMB_*` definitions provide the context for the tail of gamma-correction RAM B region maps seen at this chunk start.
- Next chunk: `CM1_CM_BLNDGAM_RAMB_START_BASE_CNTL_G` is incomplete here; the matching `CM_BLNDGAM_RAMB_EXP_REGION_START_BASE_G_MASK` and subsequent `START_BASE_CNTL_R`, end controls, offsets, and RAM B region maps continue after line 24594.
- Whole-file context: include guards, generated provenance comments, and surrounding DCN 3.1.4 macro families are outside this chunk.
- External context: register addresses, reset values, valid enumerations, access policies, and programming sequences are not present in this `sh_mask` slice.
