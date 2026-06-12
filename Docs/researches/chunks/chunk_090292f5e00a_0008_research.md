# Chunk Research: chunk_090292f5e00a_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 17608-20121

## Scope

This chunk is a middle slice of the generated DCN 3.1.5 register shift/mask header. It contains preprocessor constants only: `#define` macros for register bitfield `__SHIFT` values and `_MASK` values. There are no functions, structs, enums, includes, executable statements, or local mutable objects in this range.

The chunk starts inside the `CM2_CM_BLNDGAM_RAMB_REGION_*` field table, continues through the tail of DPP2 color-management fields, then covers several DPP2/DPP3 display-pipe blocks. It ends inside `CM3_CM_SHAPER_RAMB_REGION_0_1`, so both the first and last register families are cross-chunk continuations.

Visible address-block transitions are:

- DPP2 CM tail: `CM2_CM_BLNDGAM_RAMB_REGION_28_29` through `CM2_CM_TEST_DEBUG_DATA`.
- `dce_dc_dpp2_dispdec_dpp_top_dispdec`: `DPP_TOP2_*` control, reset, CRC, and host-read fields.
- `dce_dc_dpp2_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON13_*` counter/control/state fields.
- `dce_dc_dpp3_dispdec_cnvc_cfg_dispdec`: `CNVC_CFG3_*` pixel-format, conversion, color-key, pre-CSC, degamma, and alpha fields.
- `dce_dc_dpp3_dispdec_cnvc_cur_dispdec`: `CNVC_CUR3_*` cursor control/color/FP scale-bias fields.
- `dce_dc_dpp3_dispdec_dscl_dispdec`: `DSCL3_*` scaler, line-buffer, memory-power, output-buffer, blanking, overscan, and recout fields.
- `dce_dc_dpp3_dispdec_cm_dispdec`: `CM3_CM_*` color-management fields through the start of shaper RAM B region fields.

## APIs And Data Defined

- The public API surface is roughly 2,115 generated `#define` macros.
- Macros follow the generated naming convention `<REGISTER>__<FIELD>__SHIFT` for bit positions and `<REGISTER>__<FIELD>_MASK` for field masks.
- Numeric values are compile-time constants, mostly hexadecimal bit positions such as `0x0`, `0xc`, `0x10`, `0x1c`, and hexadecimal masks such as `0x000001FFL`, `0x70000000L`, or block-specific wider fields.
- The most common visible prefixes by count are `CM3`, `CM2`, `DSCL3`, `CNVC`, `DC`, and `DPP`, reflecting DPP color, scaler, conversion, cursor, top-control, and perfmon blocks.

Major visible register families:

- `CM2_CM_BLNDGAM_RAMB_REGION_*`: the final visible blend gamma RAM B region pairs for DPP2. Each pair exposes LUT offset and segment-count shifts/masks for two adjacent regions.
- `CM2_CM_SHAPER_*`: DPP2 shaper LUT control, per-channel offsets/scales, RAM A/RAM B start/end controls, and region segment tables.
- `CM2_CM_3DLUT_*`: DPP2 3D LUT mode, index/data, read/write control, normalization, output offsets, and memory power status/control.
- `DPP_TOP2_*`: DPP2 top-level control flags, reset bits, CRC capture/control fields, and host-read control.
- `DC_PERFMON13_*`: DPP2 performance-counter selection, clear/send/manual-trigger controls, counter-state fields, overflow/interrupt fields, and high/low value registers.
- `CNVC_CFG3_*`: DPP3 input pixel format, expansion/round/truncation control, floating-point conversion bias/scale, color keying, alpha LUT, pre-dealpha, pre-CSC coefficients, coefficient-format, pre-degamma, and pre-realpha controls.
- `CNVC_CUR3_*`: DPP3 cursor enable/mode/2x-magnify/pitch/line-per-chunk fields plus cursor colors and floating-point scale/bias.
- `DSCL3_*`: DPP3 scaler coefficient RAM access, mode and tap controls, manual replication, horizontal/vertical scale ratios and init values, black color, update/autocal, overscan, OTG blanking, recout/MPC sizing, line-buffer format and memory-power fields, output-buffer control, and memory-power control.
- `CM3_CM_*`: DPP3 color-management control, post-CSC and gamut-remap matrix coefficients, bias fields, gamma-correction LUTs and RAM A/B regions, blend-gamma LUTs and RAM A/B regions, HDR multiplier, memory power, dealpha, coefficient format, and shaper LUT/RAM A fields.

## Control Flow

There is no direct runtime control flow in this chunk. The macros affect control flow indirectly through generated register-access tables and update helpers elsewhere in the AMD display driver.

The typical consuming flow is:

1. A DCN 3.1.5 implementation source includes this header with the matching offset header.
2. Register-list macros or hand-written register tables refer to symbolic register fields by token pasting or direct macro names.
3. Driver helpers use the `__SHIFT` and `_MASK` pair to pack, update, read, or decode a field in a 32-bit hardware register.
4. The resulting MMIO writes program DPP2/DPP3 color-management, scaler, cursor, converter, perfmon, and memory-power state.

Because this chunk only supplies field layout data, its correctness determines whether later code writes the intended bit range. A bad shift or mask compiles cleanly but can make driver control paths update adjacent fields, fail to clear status bits, misprogram LUT parameters, or read the wrong perfmon status.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to mutate hardware state in DPP2 and DPP3 display-pipe blocks.
- Visible color state includes post-CSC matrices, gamut remap matrices, per-channel bias, gamma-correction LUTs, blend-gamma LUTs, shaper LUTs, 3D LUT state, HDR multiplier, degamma/dealpha/realpha enablement, and coefficient format selection.
- Visible scaler/converter state includes surface pixel format, color keying, pre-CSC coefficients, scaling ratios, tap selection, coefficient RAM programming, recout/MPC dimensions, OTG blanking values, overscan, line-buffer data format, and output-buffer controls.
- Visible power/debug state includes memory power force/disable/status fields for CM, DSCL, line-buffer/output-buffer memories, DPP soft reset fields, CRC fields, host-read control, test-debug index/data, and perfmon state/value/interrupt controls.
- Many LUT region tables use repeated two-region packing: lower-region offset and segment count occupy low bits, while the adjacent region offset and segment count occupy high bits. This repeated pattern is an invariant for both gamma/blend/shaper RAM A and RAM B tables.

## Dependencies

- This header is protected by the file-level `_dcn_3_1_5_SH_MASK_HEADER` include guard opened near the top of the file and closed after later chunks.
- Known in-tree include sites for this generated header include:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_factory_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_translate_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`
- The companion offset header, expected to be `dcn_3_1_5_offset.h`, supplies register addresses and base indices. This chunk only supplies bit layouts.
- Field macros are normally consumed by AMD display register helper patterns such as `REG_FIELD`, `REG_UPDATE`, `REG_SET`, `REG_GET`, or generated register-list macros in DCN resource, DPP, DSCL, CM, IRQ, GPIO, and DMUB code.
- Hardware semantics depend on the DCN 3.1.5 ASIC register database that generated this file. The generator/source database is not present in this chunk.

## Risks And Invariants

- Generated-map fidelity is the main invariant. Any manual change to a shift or mask can silently corrupt MMIO field packing.
- Shift/mask pairs must remain consistent: a field mask should cover the bit range implied by its shift and field width. This chunk includes many repeated patterns where copy/paste mistakes would be difficult to spot by review alone.
- Macro names are API, not comments. Token-pasting consumers depend on exact register and field spellings such as `CM3_CM_BLNDGAM_RAMB_REGION_30_31__CM_BLNDGAM_RAMB_EXP_REGION31_NUM_SEGMENTS_MASK`.
- The chunk begins and ends mid-family. Chunk-local completeness checks will see missing earlier `CM2_CM_BLNDGAM_RAMB_REGION_0_1` through `26_27` context and missing later `CM3_CM_SHAPER_RAMB_REGION_0_1` completion.
- Instance numbers matter. `CM2`/`DPP_TOP2`/`DC_PERFMON13` describe DPP2-related fields, while `CNVC_CFG3`/`CNVC_CUR3`/`DSCL3`/`CM3` describe DPP3-related fields. Accidentally substituting instance suffixes could compile but target the wrong display pipe.
- Memory power fields are especially sensitive because force/disable/status bits are adjacent and sometimes multi-bit. Wrong masks can leave memories powered unexpectedly or inaccessible during LUT/scaler programming.
- Perfmon and debug fields include clear, interrupt, and overflow controls. Mispacked fields may lose diagnostic data or create spurious performance-monitor interrupts.
- LUT and region-table fields are dense. The same masks recur across RAM A/RAM B and gamma/blend/shaper blocks; automated comparison against the generated source is safer than hand edits.

## Unresolved Cross-Chunk References

- Lines before 17608 contain the start of the file, the include guard, earlier DCCG/DPP/HUBP-style field definitions, and the earlier portions of `CM2_CM_BLNDGAM_RAMB_REGION_*` that this chunk continues.
- Lines after 20121 contain the rest of `CM3_CM_SHAPER_RAMB_REGION_0_1`, later `CM3_CM_SHAPER_RAMB_REGION_*` entries, subsequent DCN 3.1.5 register field families, and the final `#endif`.
- The matching offset macros for these registers are outside this chunk, so absolute MMIO addresses cannot be derived here.
- The C code paths that use these field macros are outside the chunk. Field-level intent is inferred from generated names and address-block comments, not from direct driver behavior in this slice.
- The authoritative generated-register source is not visible, so this report cannot validate whether repeated masks, reserved gaps, or field widths are hardware-intentional beyond local naming consistency.
