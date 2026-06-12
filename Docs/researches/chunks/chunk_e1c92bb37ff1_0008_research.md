# Chunk Research: chunk_e1c92bb37ff1_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`  
Line range: 15479-17699

## Scope

This chunk is a generated AMD DCN 3.5 shift/mask header segment. It contains preprocessor constants only: no C functions, structs, enums, runtime branches, or executable statements. The visible API is 2,218 `#define` macros: 1,108 `__SHIFT` constants and 1,110 `_MASK` constants.

The range begins inside `CURSOR0_3_DMDATA_CNTL`, after the `DMDATA_UPDATED` and `DMDATA_REPEAT` shifts/masks from the preceding chunk, and ends after the masks for `DC_PERFMON11_PERFMON_CNTL`, immediately before `DC_PERFMON11_PERFMON_CNTL2` and later `DC_PERFMON11_PERFMON_CVALUE_*` fields in the following chunk.

Major visible areas:

- Tail of `CURSOR0_3` DMDATA control/status/software data fields.
- Complete `DC_PERFMON9` field definitions.
- DPP0 top-level, CNVC0 converter, cursor, DSCL0 scaler/output-buffer, and CM0 color-management/gamma-correction fields.
- Complete `DC_PERFMON10` field definitions.
- DPP1 top-level, CNVC1 converter, cursor, DSCL1 scaler/output-buffer, and CM1 color-management/gamma-correction fields.
- Start of `DC_PERFMON11`, through `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, and `PERFMON_CNTL`.

## APIs

The exported API is a flat macro namespace for MMIO register-field programming:

- `REGISTER__FIELD__SHIFT` gives the bit position for a hardware register field.
- `REGISTER__FIELD_MASK` gives the matching 32-bit mask, normally with an `L` literal suffix.
- Register instance ownership is encoded in prefixes such as `DPP_TOP0`, `CNVC_CFG0`, `DSCL0`, `CM0`, `DPP_TOP1`, `CNVC_CFG1`, `DSCL1`, `CM1`, and `DC_PERFMON9/10/11`.

Important macro families in this chunk:

- `CURSOR0_3_DMDATA_*`: cursor-associated DMDATA mode/size masks, QoS mode/level/deadline delta, done/underflow/clear status, software updated/repeat/size, and software data payload.
- `DC_PERFMON9_*` and `DC_PERFMON10_*`: full performance monitor register-field sets, including event selection, counted-value selection, increment mode, hardware/run enable controls, counter-off/restart/interrupt controls, per-counter state selectors, perfmon state/report count, counter-off interrupt status/ack, current-value interrupt status/ack bits, high/low counter value fields, and read selectors.
- `DC_PERFMON11_*`: the beginning of another performance monitor instance, covering counter controls, counter control 2, counter state, and perfmon control through line 17699.
- `DPP_TOP0_*` and `DPP_TOP1_*`: DPP instance clock enables/gating controls, soft reset bits, CRC captured values, CRC control and trigger fields, and host-read control.
- `CNVC_CFG0_*` and `CNVC_CFG1_*`: converter surface pixel format, format control, fixed-point conversion bias/scale, color-key control and values, alpha 2-bit LUT entries, pre-dealpha, pre-CSC mode, pre-CSC matrix coefficients for primary and alternate paths, coefficient format, pre-degamma, and pre-realpha fields.
- `CNVC_CUR0_*` and `CNVC_CUR1_*`: cursor enable/mode/format/2x-magnify/degamma/expansion/HDR-mult fields, cursor color registers, and cursor floating-point scale/bias.
- `DSCL0_*` and `DSCL1_*`: scaler coefficient RAM tap selection/data, scaler mode, luma/chroma tap controls, DSCL control, 2-tap hardcoded/sharpness controls, manual replication, horizontal/vertical scale ratios and filter phases, black color, update/autocal, overscan, OTG blank geometry, recout/MPC geometry, line-buffer format/memory, vertical counter, DSCL memory power control/status, and output-buffer controls.
- `CM0_CM_*` and `CM1_CM_*`: color-management control, post-CSC and alternate post-CSC matrices, gamut remap and alternate gamut remap matrices, bias, gamma-correction control, LUT index/data/write controls, RAM A/B piecewise start/end/slope/base/offset settings, RAM A/B region pair descriptors, HDR multiplier, gamma RAM memory power control/status, dealpha, coefficient format, and for CM0 only in this chunk, `CM0_CM_TEST_DEBUG_INDEX`.

Repeated gamma-correction region-pair registers use a stable packing pattern: lower region LUT offset at bits 0-8, lower region segment count at bits 12-14, upper region LUT offset at bits 16-24, and upper region segment count at bits 28-30. This pattern appears for `CM0_CM_GAMCOR_RAMA/RAMB_REGION_*` and `CM1_CM_GAMCOR_RAMA/RAMB_REGION_*`.

These macros are consumed with companion register-address headers and AMDGPU display/DC register access helpers. This chunk does not provide register addresses, legal enum values, side-effect semantics, or programming sequences.

## Control Flow

There is no executable control flow in this chunk. The practical compile-time use is:

1. DCN 3.5 display code includes this generated shift/mask header.
2. Register helpers choose a register address from companion offset headers.
3. Driver code combines a matching `__SHIFT` and `_MASK` pair to pack, extract, or update MMIO fields.

The definition order follows generated hardware block order rather than runtime call order:

1. Finish the DPP3 cursor DMDATA field set from the previous chunk.
2. Define the `DC_PERFMON9` performance monitor instance.
3. Define DPP0 top, converter, cursor, scaler, output-buffer, and color-management fields.
4. Define the `DC_PERFMON10` performance monitor instance.
5. Define DPP1 top, converter, cursor, scaler, output-buffer, and color-management fields.
6. Start the `DC_PERFMON11` performance monitor instance.

Within most registers, shift macros precede the matching mask macros. The first register in this chunk is an exception because the line range starts after part of `CURSOR0_3_DMDATA_CNTL` was already emitted.

## State

This header describes hardware register state, not mutable C program state. Visible state categories include:

- Cursor DMDATA state: DMDATA transfer mode/size, QoS behavior, completion/underflow status and clear bit, software-update/repeat/size controls, and software-provided data.
- Perfmon state: event selection, counted-value source/type, increment mode, hardware start/stop controls, run-enable behavior, counter-off controls, restart, interrupt enable/status/ack, individual counter states, report counts, high/low count values, and read selectors for perfmon instances 9 and 10, plus the first part of instance 11.
- DPP top-level state: clock enable and clock-gating disable controls, soft reset of CNVC/DSCL/CM/OBUF subblocks, CRC capture and comparison controls, CRC result values, and host-read behavior.
- Converter and cursor state: pixel format, alpha modes, color format/expansion/degamma/HDR multiplier selections, floating-point bias/scale, color-keying, alpha LUT entries, pre-dealpha, pre-CSC matrices and alternate matrices, pre-degamma, pre-realpha, cursor format/mode/magnification/degamma/expansion, cursor colors, and cursor FP scale/bias.
- Scaler/output state: scaler coefficient RAM data path, scaler enable/mode/tap configuration, 2-tap hardcoded/sharpness controls, manual replication, luma/chroma horizontal and vertical scaling ratios and initial phases, black color, update/autocal controls, overscan and blank-window geometry, recout/MPC sizes, line-buffer format and memory partitions, memory power controls/status, vertical counter, and OBUF memory controls.
- Color-management state: CM bypass/update and CSC/gamut remap mode, post-CSC matrices, alternate post-CSC matrices, gamut remap matrices, alternate gamut remap matrices, bias, gamma-correction LUT index/data/write masks, RAM A/B piecewise curve parameters, region offset/segment descriptors, HDR multiplier coefficient, gamma RAM memory power force/disable/status, dealpha, coefficient format, and CM0 test debug index/write-enable.

Transitions such as soft reset, update pending, LUT write enable, perf counter restart, interrupt acknowledgement, underflow clear, and memory power force/disable are represented only as bit positions and masks. Their timing, read/write semantics, and hardware side effects are defined outside this chunk.

## Dependencies

- Companion DCN 3.5 register offset/address headers are required to map these field masks to actual MMIO addresses.
- AMDGPU DC register helpers depend on exact generated names and the pairing of `REGISTER__FIELD__SHIFT` with `REGISTER__FIELD_MASK`.
- Runtime display code supplies pipe/DPP instance selection, locking, double-buffer update sequencing, interrupt handling, power sequencing, and value validation.
- Hardware documentation or generator metadata is required for legal values of multi-bit fields such as perfmon event IDs, scaler modes, tap counts, format controls, pixel formats, CSC/gamut modes, memory power states, CRC selections, cursor modes, and LUT write modes.
- Adjacent chunks are needed to complete the partial `CURSOR0_3_DMDATA_CNTL` context before this line range and the remainder of `DC_PERFMON11` after this line range.

## Risks And Edge Cases

- The chunk starts with only two masks from `CURSOR0_3_DMDATA_CNTL`; the matching shifts and earlier masks are outside the requested range. A report or validator limited to this chunk will see that register as incomplete.
- The chunk ends immediately before `DC_PERFMON11_PERFMON_CNTL2`; `DC_PERFMON11` is therefore only partially represented here, unlike `DC_PERFMON9` and `DC_PERFMON10`.
- Macro names are highly repetitive across DPP instance numbers, CM RAM banks, RGB channel suffixes, matrix rows, and region-pair numbers. Pairing a mask from `CM0` with a `CM1` register address, or a `RAMA` mask with a `RAMB` address, can compile but program the wrong hardware field.
- Some generated field names intentionally include doubled terms such as `PERFCOUNTER_OFF_MASK_MASK` because the hardware field is named `PERFCOUNTER_OFF_MASK`. Renaming would break generated consumers.
- Masks are untyped integer constants. Callers must preserve the intended 32-bit register width, shift values correctly, and ensure values do not overflow the mask.
- Status and ack fields expose only bit locations. The header does not indicate read-only, write-one-to-clear, latch, polling, or ordering requirements.
- Memory power, soft reset, LUT programming, scaler update, and CRC trigger fields are side-effecting hardware controls; this chunk does not encode required delays, synchronization, or safe update windows.
- Similar-looking layouts across DCN generations and DPP instances should not be assumed equivalent without checking the matching DCN 3.5 address and mask headers.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `CURSOR0_3_DMDATA_CNTL`, including `DMDATA_UPDATED__SHIFT`, `DMDATA_REPEAT__SHIFT`, `DMDATA_MODE__SHIFT`, `DMDATA_SIZE__SHIFT`, `DMDATA_UPDATED_MASK`, and `DMDATA_REPEAT_MASK`.
- The preceding chunk also contains nearby `CURSOR0_3_DMDATA_ADDRESS_HIGH/LOW` fields, which are part of the same cursor DMDATA programming sequence but outside this requested range.
- The following chunk contains the continuation of `DC_PERFMON11`, beginning with `DC_PERFMON11_PERFMON_CNTL2` and then `DC_PERFMON11_PERFMON_CVALUE_INT_MISC`, counter value low/high, and related fields.
- Companion offset headers and driver call sites are required to determine which runtime paths program these fields and whether all exposed bitfields are actively used on this ASIC.
