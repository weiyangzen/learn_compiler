# Chunk Research: chunk_9d88fdd538c7_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 14905-17426

## Scope

This chunk is a generated-style AMD DCN 3.1.6 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register field bit shifts and masks. There are no function bodies, type declarations, structs, enums, inline helpers, or direct MMIO operations in the requested range.

The range begins inside the `dce_dc_dpp0_dispdec_cm_dispdec` address block, at the final mask for `CM0_CM_POST_CSC_C13_C14`, then continues through most of the DPP0 color-management field map. It crosses into DPP0 top-level control/CRC and DPP0 performance-monitor fields, then covers DPP1 CNVC configuration, DPP1 cursor, DPP1 scaler, and the beginning of DPP1 color-management fields. It ends inside `CM1_CM_GAMCOR_RAMA_REGION_20_21`, after the first mask for region 20.

## APIs And Data Contract

The exported API surface is a large set of C preprocessor symbols named in the AMD generated convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask for that field.

The visible register groups include:

- `CM0_*` color-management registers for DPP0: post-CSC and gamut-remap matrices, bias, gamma correction (`GAMCOR`), blending gamma (`BLNDGAM`), HDR multiplier, coefficient formats, shaper LUTs, 3D LUTs, memory-power controls/status, and test/debug index/data.
- `DPP_TOP0_*` top-level DPP0 controls: clock enables/gating, soft reset for CNVC/DSCL/CM/OBUF, CRC result and CRC control fields, and host read throttling.
- `DC_PERFMON11_*` DPP0 performance counter and performance monitor fields: event selection, counter state, run/stop gating, interrupt status/ack bits, counter high/low values, and read selectors.
- `CNVC_CFG1_*` DPP1 converter configuration: surface pixel format, format expansion/conversion/crossbar, floating-point bias/scale, color key ranges, alpha LUT, pre-dealpha/pre-realpha, pre-CSC matrix/bias registers, pre-degamma selection, and coefficient format.
- `CNVC_CUR1_*` DPP1 cursor fields: cursor enable/mode/update pending, ROM/pixel-alpha options, 24-bit cursor colors, and cursor floating-point scale/bias.
- `DSCL1_*` DPP1 scaler fields: coefficient RAM selection/data, scaler mode and tap control, 2-tap sharpening, manual replication, horizontal/vertical luma and chroma ratios/init phases, black color, update/autocal controls, overscan, OTG blanking windows, recout/MPC sizes, line-buffer format/partitioning, memory-power controls/status, and output-buffer controls.
- `CM1_*` initial DPP1 color-management fields: CM bypass/update status, post-CSC matrix/bias, gamut remap matrix/bias, gamma correction control/LUT access, and `GAMCOR_RAMA` region start/end/offset/region fields through part of regions 20/21.

Most matrix and paired-value registers use low/high 16-bit halves with shifts `0x0` and `0x10` and masks `0x0000FFFFL`/`0xFFFF0000L`. Region descriptors commonly pack two regions per register with LUT offsets at bits 0 and 16 and segment counts at bits 12 and 28, using masks such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.

## Control Flow

There is no local runtime control flow. Runtime behavior is created when other display driver code includes this header, builds register-field tables from these symbols, and passes them to AMD DC MMIO helper macros/functions.

The implied control flow for consumers is:

1. A DCN 3.1.6 DPP instance selects a register address from the matching `*_offset.h` header.
2. The driver selects one or more field symbols from this `*_sh_mask.h` header.
3. Register helper code shifts input values by the `__SHIFT` value, masks them with the matching `_MASK`, and writes or reads the MMIO register.
4. Hardware state then controls color conversion, LUT access, scaler setup, cursor format, performance counters, CRC, clock gating, reset, or memory-power behavior.

Several fields expose hardware pending/current state, such as `*_UPDATE_PENDING`, `*_MODE_CURRENT`, `*_SELECT_CURRENT`, `*_COEF_RAM_SELECT_CURRENT`, memory-power state fields, CRC pending/status bits, and performance-counter active/state bits. These are not updated by code in this chunk; they are read or written through hardware registers by consumers.

## State And Semantics

The chunk defines immutable compile-time metadata for mutable hardware state. The stateful entities represented by the macros are hardware registers, not C variables.

Key state categories visible in this chunk:

- DPP0 color pipeline state: post-CSC/gamut-remap matrices, gamma and blending gamma LUT RAM A/B region tables, shaper LUT RAM A/B region tables, 3D LUT indexing/data, output normalization/offset/scale, and memory-power controls.
- DPP0 top/perf state: clock gating, soft reset, CRC capture settings/results, host-read pacing, performance counter selection/mode/state, interrupt status/ack, and counter values.
- DPP1 input conversion state: pixel format, alpha handling, color key thresholds, pre-CSC/pre-degamma, cursor mode/colors, and floating-point conversion scale/bias.
- DPP1 scaler state: coefficient RAM contents, mode, tap counts, filter ratios and initial phases for luma/chroma, output rectangles, line-buffer partitioning, and memory/OBUF power state.
- DPP1 color state begins here and continues beyond the chunk, including CM bypass, post-CSC, gamut-remap, bias, and gamma correction RAM A setup.

The register naming encodes pipeline instance. `CM0`, `DPP_TOP0`, and `DC_PERFMON11` belong to DPP0-related address blocks in this file, while `CNVC_CFG1`, `CNVC_CUR1`, `DSCL1`, and `CM1` belong to DPP1-related blocks. Correct consumers must use instance-matched register offsets and field masks together.

## Dependencies

Visible and nearby dependencies include:

- The matching register offset/header definitions for DCN 3.1.6. This file gives bit layout, not MMIO addresses.
- AMD display register helper macros that consume generated `__SHIFT` and `_MASK` names, such as `REG_SET`, `REG_UPDATE`, `REG_GET`, and register field table macros used in DCN DPP code.
- DPP color-management code that programs CSC, gamut remap, gamma correction, blending gamma, shaper LUT, and 3D LUT registers.
- DPP scaler and converter code that programs CNVC, cursor, DSCL, line-buffer, and OBUF registers.
- DPP diagnostics and control paths that use CRC, perfmon, clock-gating, soft-reset, host-read, and memory-power fields.
- Adjacent generated chunks of this same header for complete register groups, especially because this chunk starts and ends inside logical register definitions.
- Hardware documentation or the generator database that produced these field positions; the semantic range and legal enum values for many fields are not present in this header.

## Risks And Edge Cases

- The chunk is not self-contained. Line 14905 is only the last mask for `CM0_CM_POST_CSC_C13_C14`; the comment, shifts, and first mask are immediately before the requested range. Line 17426 is only the first mask for `CM1_CM_GAMCOR_RAMA_REGION_20_21`; the remaining masks are immediately after the range.
- Many fields are repeated across DPP instances with nearly identical names but different numeric instance prefixes. Mixing `CM0` masks with `CM1` offsets, or DPP0 top fields with DPP1 blocks, can silently program the wrong hardware lane.
- Some names intentionally contain doubled suffix words, for example `*_MASK_MASK`, where the field itself is named `*_MASK`. String-based tooling that strips `_MASK` naively can misidentify the field.
- Field values are masks, not widths. Consumers must combine each mask with its paired shift; treating the mask as an unshifted width mask would corrupt nonzero-offset fields.
- Hardware status and acknowledge fields share registers with control fields in the perfmon/CRC areas. Read-modify-write helpers must preserve unrelated status bits and use the documented write-one-to-clear semantics where applicable; those semantics are not visible in this chunk.
- Memory-power and reset fields can affect live display blocks. Incorrect writes may power down LUT/line-buffer/OBUF memories or reset CNVC/DSCL/CM while a pipe is active.
- Generated numeric constants have little local redundancy beyond shift/mask pairing. Manual edits are high risk and should be validated against the generated source or hardware register specification.

## Unresolved Cross-Chunk References

- The `dce_dc_dpp0_dispdec_cm_dispdec` address block starts before this range, including `CM0_CM_CONTROL`, `CM0_CM_POST_CSC_CONTROL`, `CM0_CM_POST_CSC_C11_C12`, and most of `CM0_CM_POST_CSC_C13_C14`.
- The `CM1_CM_GAMCOR_RAMA_REGION_20_21` definition completes after line 17426, and subsequent `CM1_CM_GAMCOR_RAMA` regions plus the rest of `CM1` color management are outside this chunk.
- The matching address-offset definitions and register list macros are not visible here, so exact MMIO addresses and instance wiring require other generated headers.
- Consumer code paths that decide legal values, sequencing, locking, update timing, and polling behavior are outside this chunk.
- Hardware enum meanings for fields such as pixel formats, CSC/gamut/gamma modes, perfmon event selectors, scaler modes, coefficient RAM selectors, and memory-power modes are not encoded in the shift/mask file.
