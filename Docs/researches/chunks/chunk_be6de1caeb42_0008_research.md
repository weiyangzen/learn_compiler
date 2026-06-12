# Chunk Research: chunk_be6de1caeb42_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`  
Line range: 15467-17687

## Scope

This chunk is a generated AMD DCN 3.5.1 register shift/mask header segment. It contains preprocessor constants only: no C functions, structs, enums, runtime branches, or executable statements. The visible API is 2,218 `#define` macros: 1,109 `__SHIFT` constants and 1,109 `_MASK` constants, plus a small generated comment/spacing gap around `CM0_CM_TEST_DEBUG_INDEX`.

The line range begins inside the `CURSOR0_3_DMDATA_STATUS` register field set, after `DMDATA_DONE__SHIFT` from the previous chunk. It ends on the first `DC_PERFMON11_PERFMON_CVALUE_INT_MISC` shift definition, before the remaining status/ack shifts and all masks for that register in the following chunk.

Major visible areas:

- Tail of `CURSOR0_3` DMDATA status/software-data fields.
- Complete `DC_PERFMON9` field definitions.
- DPP0 top-level, CNVC0 converter/cursor, DSCL0 scaler/output-buffer, and CM0 color-management/gamma-correction fields.
- Complete `DC_PERFMON10` field definitions.
- DPP1 top-level, CNVC1 converter/cursor, DSCL1 scaler/output-buffer, and CM1 color-management/gamma-correction fields.
- Partial `DC_PERFMON11` field definitions through `PERFMON_CNTL2`, plus only `PERFCOUNTER_INT0_STATUS__SHIFT` from `PERFMON_CVALUE_INT_MISC`.

## APIs

The exported interface is a flat macro namespace for MMIO register-field programming:

- `REGISTER__FIELD__SHIFT` gives the field bit position.
- `REGISTER__FIELD_MASK` gives the matching 32-bit mask, with most values using an `L` suffix.
- Register instance ownership is encoded in generated prefixes such as `DPP_TOP0`, `CNVC_CFG0`, `DSCL0`, `CM0`, `DPP_TOP1`, `CNVC_CFG1`, `DSCL1`, `CM1`, and `DC_PERFMON9/10/11`.

Important macro families in this chunk:

- `CURSOR0_3_DMDATA_STATUS`, `CURSOR0_3_DMDATA_SW_CNTL`, and `CURSOR0_3_DMDATA_SW_DATA`: DMDATA underflow status/clear, done mask, software update/repeat/size controls, and software data payload.
- `DC_PERFMON9_*` and `DC_PERFMON10_*`: complete performance monitor instances, including event select, counted-value select/type, increment mode, hardware control selection, run-enable behavior, counter-off/restart/interrupt controls, per-counter state selectors, perfmon state/report count, counter-off interrupt status/ack, current-value interrupt status/ack bits, high/low counter value fields, and read selectors.
- `DC_PERFMON11_*`: partial performance monitor instance covering `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, and the first field shift of `PERFMON_CVALUE_INT_MISC`.
- `DPP_TOP0_*` and `DPP_TOP1_*`: DPP clock enable/gating controls, soft reset bits for CNVC/DSCL/CM/OBUF, CRC value registers, CRC control fields, and host-read control.
- `CNVC_CFG0_*` and `CNVC_CFG1_*`: converter surface pixel format, format control, floating-point conversion bias/scale, color keying, alpha 2-bit LUT, pre-dealpha, pre-CSC mode, pre-CSC coefficient matrices for primary and alternate paths, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR0_*` and `CNVC_CUR1_*`: cursor enable/mode/format, 2x magnify, degamma, expansion, HDR multiplier, cursor color registers, and cursor floating-point scale/bias.
- `DSCL0_*` and `DSCL1_*`: scaler coefficient RAM access, scaler mode and taps, DSCL control, 2-tap hardcoded/sharpness controls, manual replication, luma/chroma scaling ratios and filter initial phases, black color, update/autocal, overscan, OTG blank windows, recout/MPC geometry, line-buffer format/memory, vertical counter, memory power controls/status, and output-buffer controls.
- `CM0_CM_*` and `CM1_CM_*`: color-management control, post-CSC and alternate post-CSC matrices, gamut remap and alternate gamut remap matrices, bias, gamma-correction control, LUT index/data/write controls, RAM A/B piecewise curve parameters, RAM A/B region descriptors, HDR multiplier, gamma RAM memory power control/status, dealpha, and coefficient format. `CM0_CM_TEST_DEBUG_INDEX` is also present in this chunk; a corresponding `CM1` test-debug register is not visible before the range moves to `DC_PERFMON11`.

Repeated gamma-correction region-pair registers use a stable packing pattern for both CM instances and both RAM banks: lower region LUT offset at bits 0-8, lower region segment count at bits 12-14, upper region LUT offset at bits 16-24, and upper region segment count at bits 28-30.

## Control Flow

There is no executable control flow. The practical compile-time flow is:

1. DCN 3.5.1 display code includes this generated shift/mask header.
2. Companion register-address headers identify the MMIO register offset for a selected block instance.
3. Driver register helpers combine a matching `__SHIFT` and `_MASK` pair to pack, extract, or update field values.

The definition order follows generated hardware block order rather than runtime call order:

1. Finish the visible tail of DPP3 cursor DMDATA status/software fields.
2. Define `DC_PERFMON9`.
3. Define DPP0/CNVC0/DSCL0/CM0 fields.
4. Define `DC_PERFMON10`.
5. Define DPP1/CNVC1/DSCL1/CM1 fields.
6. Start `DC_PERFMON11`, ending inside `PERFMON_CVALUE_INT_MISC`.

Within each register, the generated convention is that all shifts for that register appear before the masks. The chunk boundaries break this convention for `CURSOR0_3_DMDATA_STATUS` at the start and `DC_PERFMON11_PERFMON_CVALUE_INT_MISC` at the end.

## State

This header describes hardware register state, not mutable C program state. Visible state categories include:

- Cursor DMDATA state: completion/underflow bits, underflow clear, software updated/repeat controls, software DMDATA size, and software-provided DMDATA payload.
- Perfmon state: event selection, counted-value source/type, increment mode, hardware stop/run controls, run-enable start/stop selection, counter-off controls, restart, interrupt enable/status/ack, per-counter state selectors, report counts, high/low count values, and read selectors for instances 9 and 10, plus the first portion of instance 11.
- DPP top-level state: clock enables and clock-gating disables, soft reset controls, CRC capture/compare controls, CRC values, CRC trigger selection, and host-read behavior.
- Converter/cursor state: pixel format, alpha mode, color expansion/format selection, floating-point bias/scale, color-key control and values, alpha LUT entries, pre-dealpha, pre-CSC matrix programming, pre-degamma, pre-realpha, cursor mode/format/magnification/degamma/expansion, cursor colors, and cursor scale/bias.
- Scaler/output state: coefficient RAM selection/data, scaler enable and tap modes, 2-tap hardcoded coefficients, sharpness, manual replication, luma/chroma horizontal and vertical ratios/phases, black color, update/autocal controls, overscan/blank geometry, recout/MPC sizes, line-buffer format/memory partitions, vertical counter, DSCL memory power controls/status, and OBUF memory controls.
- Color-management state: CM bypass/update and mode controls, post-CSC and gamut remap matrices, alternate matrix paths, bias values, gamma LUT access, RAM A/B curve start/end/slope/base/offset values, region offset/segment descriptors, HDR multiplier, gamma RAM memory power force/disable/status, dealpha, coefficient format, and CM0 test debug index/write enable.

Side-effecting transitions such as soft reset, LUT write enable, perf counter restart, interrupt acknowledgement, DMDATA underflow clear, memory power force/disable, scaler update, and CRC trigger are represented only as bit positions and masks. Timing, ordering, read/write permissions, and latch semantics are outside this chunk.

## Dependencies

- Companion DCN 3.5.1 register offset/address headers are required to map these fields to MMIO addresses.
- AMDGPU DC register helper macros depend on exact generated names and matching `REGISTER__FIELD__SHIFT`/`REGISTER__FIELD_MASK` pairs.
- Runtime display code supplies pipe/DPP instance selection, locking, double-buffer update sequencing, interrupt handling, power sequencing, and value validation.
- Hardware documentation or generator metadata is required for legal values of multi-bit fields such as perfmon event IDs, scaler modes, tap counts, pixel formats, CSC/gamut modes, coefficient formats, memory power states, CRC selections, cursor modes, and LUT write modes.
- Adjacent chunks are needed to complete the partial `CURSOR0_3_DMDATA_STATUS` context before this line range and the `DC_PERFMON11_PERFMON_CVALUE_INT_MISC` register after this line range.

## Risks And Edge Cases

- The chunk starts after `CURSOR0_3_DMDATA_STATUS__DMDATA_DONE__SHIFT`; a chunk-local parser sees the `DMDATA_DONE_MASK` without its matching shift.
- The chunk ends after only `DC_PERFMON11_PERFMON_CVALUE_INT_MISC__PERFCOUNTER_INT0_STATUS__SHIFT`; the remaining shifts and all masks for that register are outside the requested range.
- Macro names are highly repetitive across perfmon instances, DPP instance numbers, DSCL instances, CM instances, RAM A/B banks, RGB channel suffixes, matrix rows, and gamma region-pair numbers. Mixing a mask from one instance with another instance's register address can compile but program the wrong field.
- Some generated field names intentionally contain repeated words, such as `PERFCOUNTER_OFF_MASK_MASK`, because the hardware field is named `PERFCOUNTER_OFF_MASK`. Normalizing these names would break generated consumers.
- Masks are untyped preprocessor integer constants. Callers must preserve the intended 32-bit register width, shift values before masking as expected by local helpers, and avoid silently truncating values wider than a field.
- Status and ack fields expose bit locations but not access semantics. The chunk does not say whether a field is read-only, write-one-to-clear, latched, self-clearing, or synchronization-sensitive.
- Memory power, soft reset, LUT programming, scaler update, CRC trigger, and perfmon interrupt fields can have hardware side effects. The header does not encode required delays, safe update windows, or ordering against display pipe activity.
- Similar layouts across DCN generations and DPP instances should not be assumed equivalent without checking the matching DCN 3.5.1 offset and mask headers.
- The visible asymmetry where `CM0_CM_TEST_DEBUG_INDEX` appears but no `CM1_CM_TEST_DEBUG_INDEX` appears in this slice may be a chunk-boundary or generation-layout artifact; it cannot be resolved from this chunk alone.

## Unresolved Cross-Chunk References

- The preceding chunk contains `CURSOR0_3_DMDATA_ADDRESS_HIGH/LOW`, `CURSOR0_3_DMDATA_CNTL`, `CURSOR0_3_DMDATA_QOS_CNTL`, and `CURSOR0_3_DMDATA_STATUS__DMDATA_DONE__SHIFT`, which complete the cursor DMDATA programming context that this chunk begins within.
- The following chunk contains the rest of `DC_PERFMON11_PERFMON_CVALUE_INT_MISC`, including remaining interrupt status/ack shifts, `PERFMON_CVALUE_HI`, all masks, and later `DC_PERFMON11_PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`.
- The following chunk also continues into `DPP_TOP2` and later instance-2 display-pipe fields, which are likely structurally parallel to the DPP0/DPP1 groups visible here.
- Companion offset headers and driver call sites are required to determine which runtime paths program these fields and whether all exposed DCN 3.5.1 bitfields are active on this ASIC.
