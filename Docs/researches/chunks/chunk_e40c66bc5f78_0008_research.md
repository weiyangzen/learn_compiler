# Chunk Research: chunk_e40c66bc5f78_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`  
Line range: 17364-19867

## Scope

This chunk is a generated AMD DCN 2.1 register shift/mask header segment. It contains preprocessor constants only: no C functions, structs, enums, runtime branches, or executable statements. The exported surface in this line range is 2,120 `#define` macros split evenly between 1,060 `__SHIFT` constants and 1,060 `_MASK` constants.

The range starts inside `CM2_CM_BLNDGAM_RAMA_REGION_8_9` and ends inside `CM3_CM_SHAPER_RAMB_REGION_12_13`, so both chunk boundaries are partial register definitions. The complete definitions for those two registers require adjacent chunks.

Major visible areas:

- Tail of the DPP2 `CM2` color-management block, covering blend-gamma RAM A/B, HDR multiplier, memory power, dealpha, coefficient format, shaper RAM/LUT programming, 3D LUT programming, output offsets, and test debug fields.
- `dce_dc_dpp2_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`, exposing `DC_PERFMON13_*` performance counter and monitor fields.
- DPP3 top-level, converter configuration, cursor, and scaler/output-buffer fields through `DPP_TOP3_*`, `CNVC_CFG3_*`, `CNVC_CUR3_*`, and `DSCL3_*`.
- The DPP3 `CM3` color-management block through the start of shaper RAM B region descriptors.

## APIs

The API surface is a flat macro namespace for MMIO register-field programming:

- `REGISTER__FIELD__SHIFT` gives the bit position for packing or extracting a field.
- `REGISTER__FIELD_MASK` gives the corresponding 32-bit field mask, usually with an `L` integer literal suffix.
- Hardware block ownership is encoded in register prefixes such as `CM2`, `CM3`, `DPP_TOP3`, `CNVC_CFG3`, `CNVC_CUR3`, `DSCL3`, and `DC_PERFMON13`.

Important macro families in this chunk:

- `CM2_CM_BLNDGAM_*`: blend gamma LUT index/data/write-enable masks and RAM A/B start, slope, end, and region descriptors. Region pair registers use a repeated layout: lower region LUT offset at bits 0-8, lower region segment count at bits 12-14, upper region LUT offset at bits 16-24, and upper region segment count at bits 28-30.
- `CM2_CM_SHAPER_*`: shaper control, per-channel offsets/scales, LUT index/data/write-enable fields, RAM A/B start/end and region descriptors.
- `CM2_CM_3DLUT_*`: 3D LUT mode, index, data, 30-bit data path, read/write control, output normalization factor, and output offsets.
- `CM2_CM_MEM_PWR_*` and `CM2_CM_MEM_PWR_*2`: color-management LUT, 3D LUT, and related RAM memory power force/disable/mode/status bits.
- `DC_PERFMON13_*`: perf counter control, counter state, perfmon control, count-value interrupt/status/ack fields, and high/low counter value selectors.
- `DPP_TOP3_*`: DPP3 top-level clock-gating/control, soft reset, CRC value/control, and host-read control fields.
- `CNVC_CFG3_*` and `CNVC_CUR3_*`: DPP3 pixel-format/converter state, fixed-point scale/bias, color-keying, alpha LUT, cursor control, cursor colors, and cursor scale/bias.
- `DSCL3_*`: DPP3 scaler coefficient RAM, scaler mode/taps, ratios and initial phases, manual replication, overscan/blanking geometry, recout/MPC dimensions, line-buffer format and memory control, DSCL memory power, and output-buffer controls.
- `CM3_CM_*`: DPP3 color-management control, input CSC and alternate CSC matrices, gamut remap and alternate gamut remap matrices, bias, degamma LUT/RAM A/B, blend-gamma LUT/RAM A/B, HDR/memory/dealpha/coefficient-format fields, and shaper LUT/RAM A/B up to `CM3_CM_SHAPER_RAMB_REGION_12_13`.

These macros are intended to be consumed with companion register offset headers and AMDGPU/DC register access helpers. This chunk does not define register addresses, legal enum values, locking rules, or programming sequences.

## Control Flow

There is no executable control flow in this chunk. The practical compile-time flow is:

1. DCN 2.1 display code includes the generated shift/mask header.
2. Register helper macros select a register address from companion offset headers and a matching `__SHIFT`/`_MASK` pair from this file.
3. Runtime driver code combines masks, shifts, and values to read, modify, or write MMIO registers.

The definition order follows hardware block generation order rather than software call order:

1. Finish part of DPP2 `CM2` blend-gamma RAM A, then define blend-gamma RAM B and later `CM2` shaper/3D LUT/debug fields.
2. Define DPP2-associated `DC_PERFMON13` performance monitor fields.
3. Define DPP3 top, CNVC, cursor, and DSCL fields.
4. Define DPP3 `CM3` color-management fields through shaper RAM B region descriptors.

Within each register comment, generated shift macros normally precede matching mask macros. Repeated register families use consistent field packing across channel suffixes (`_R`, `_G`, `_B`) and RAM bank suffixes (`RAMA`, `RAMB`) where the hardware layout matches.

## State

This header represents hardware register state, not mutable C program state. Visible state categories include:

- DPP2 color-management state: blend-gamma and shaper LUT index/data/write masks, RAM A/B piecewise region starts, linear slopes, end values, end slopes/bases, per-region LUT offsets and segment counts, shaper offsets/scales, 3D LUT mode/index/data/read-write controls, output normalization and offsets, memory power controls/status, dealpha, coefficient format, HDR multiplier, and test-debug selection/data.
- DPP2 performance-monitor state: event selection, counted value selection, increment/run mode, hardware start/stop and off controls, restart/clear controls, interrupt enable/status/ack bits, current-value fields, and high/low counter read selectors.
- DPP3 top/converter/cursor state: DPP clock enable and gating controls, soft reset fields, CRC capture controls and values, host-read behavior, surface pixel format, format conversion controls, floating-point bias/scale, color-key values, alpha 2-bit LUT entries, cursor enable/mode/format controls, cursor colors, and cursor floating-point scale/bias.
- DPP3 scaler state: coefficient RAM tap selection/data, scaler mode, luma/chroma tap controls, two-tap hardcoded/sharpen controls, manual replication, horizontal/vertical scale ratios and initial phases, overscan, OTG blank windows, recout and MPC sizes, line-buffer data format, line-buffer memory partitions, vertical counter, DSCL memory power controls/status, and output-buffer memory power/control fields.
- DPP3 color-management state: CM bypass/update state, input CSC and alternate input CSC matrices, gamut remap matrices and alternate path matrices, bias, degamma and blend-gamma LUT/RAM descriptors, HDR multiplier, memory power control/status, dealpha, coefficient format, shaper LUT/RAM descriptors, and shaper per-channel offsets/scales.

Transitions such as reset, update pending, memory power force/disable, LUT write enable, perf counter restart, and interrupt acknowledgement are represented only as bitfields. Their side effects and required sequencing are defined by hardware behavior and driver code outside this chunk.

## Dependencies

- Companion DCN 2.1 register offset/address headers are required to bind these field masks to actual MMIO registers.
- AMDGPU display/DC helper macros depend on the generated naming contract: matching `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` symbols.
- Higher-level driver code supplies register access ordering, pipe-instance selection, locking, double-buffer update protocols, interrupt clearing behavior, and memory power sequencing.
- Hardware documentation or generated metadata is needed for legal values of multi-bit fields such as pixel formats, scaler modes, tap counts, color matrix modes, LUT modes, 3D LUT access modes, memory power states, CRC selections, and perfmon events.
- Adjacent chunks in this same oversized header are needed for the partial first and last register definitions and for the complete surrounding DPP2/DPP3 color-management families.

## Risks And Edge Cases

- The chunk begins at line 17364 after the first three shift macros and the register comment for `CM2_CM_BLNDGAM_RAMA_REGION_8_9`; validating this chunk alone will make that register appear incomplete.
- The chunk ends at line 19867 before the last shift macro and all masks for `CM3_CM_SHAPER_RAMB_REGION_12_13`; the next chunk is needed for the complete register definition.
- The macro names are highly repetitive across `CM2`, `CM3`, `RAMA`, `RAMB`, channel suffixes, and region pairs. Accidentally pairing a field mask with the wrong instance register address can compile cleanly while programming the wrong hardware field.
- Some generated field names intentionally contain repeated terms, including names ending in `_MASK_MASK`, because the hardware field itself is named `MASK`. Renaming them would break generated consumers.
- Masks are untyped integer constants. Callers must preserve the intended 32-bit width and apply the matching shift; this header does not validate enum values or field ranges.
- Similar-looking layouts across DCN generations and DPP instances should not be assumed identical without checking the matching version-specific offset and mask headers.
- Status, ack, reset, and memory-power bits expose bit positions but not read-only/write-one-to-clear semantics or timing requirements.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `CM2_CM_BLNDGAM_RAMA_REGION_8_9`, including the register comment and shifts for region 8 and the region 9 LUT offset.
- The following chunk contains the rest of `CM3_CM_SHAPER_RAMB_REGION_12_13`, including the region 13 segment-count shift and all masks, then continues later `CM3` shaper RAM B fields.
- Earlier DPP2 `CM2` definitions for CM control, input CSC, gamut remap, bias, degamma, and the start of blend-gamma RAM A are outside this chunk.
- Later DPP3 `CM3` shaper RAM B region pairs, memory power 2/status 2, 3D LUT, output normalization/offsets, and test-debug fields are outside this chunk.
- Register offsets, valid field value enums, and MMIO programming sequences for these masks are not present in this generated shift/mask segment.
