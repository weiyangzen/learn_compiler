# Chunk Research: chunk_2c0bb0959ea2_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 17427-19938

## Scope

This chunk is a middle slice of the generated DCN 3.1.6 ASIC register shift/mask header. It contains preprocessor constants only: `#define` macros for register bitfield `__SHIFT` values and `_MASK` values. There are no functions, structs, enums, includes, executable statements, or local mutable objects in this range.

The chunk starts inside the `CM1_CM_GAMCOR_RAMA_REGION_20_21` table and continues through DPP1 color-management tail fields, DPP1 top/perfmon blocks, and DPP2 converter/scaler/color-management blocks. It ends inside `CM2_CM_BLNDGAM_LUT_CONTROL`, so both boundaries are cross-chunk continuations.

Visible address-block transitions are:

- DPP1 CM tail: `CM1_CM_GAMCOR_RAMA_REGION_20_21` through `CM1_CM_TEST_DEBUG_DATA`.
- `dce_dc_dpp1_dispdec_dpp_top_dispdec`: `DPP_TOP1_*` control, reset, CRC, and host-read fields.
- `dce_dc_dpp1_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON12_*` counter/control/state/value fields.
- `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec`: `CNVC_CFG2_*` surface format, conversion, color-key, alpha, pre-CSC, degamma, and realpha fields.
- `dce_dc_dpp2_dispdec_cnvc_cur_dispdec`: `CNVC_CUR2_*` cursor control, color, and floating-point scale/bias fields.
- `dce_dc_dpp2_dispdec_dscl_dispdec`: `DSCL2_*` scaler, line-buffer, memory-power, output-buffer, blanking, overscan, and recout fields.
- `dce_dc_dpp2_dispdec_cm_dispdec`: `CM2_CM_*` color-management fields through the start of blend-gamma LUT control.

## APIs And Data Defined

- The public API surface in this chunk is 2,115 generated macros: 1,056 `__SHIFT` constants and 1,059 `_MASK` constants.
- Macros follow the generated naming convention `<REGISTER>__<FIELD>__SHIFT` for bit positions and `<REGISTER>__<FIELD>_MASK` for field masks.
- Numeric values are compile-time hexadecimal constants. Common repeated values include bit positions such as `0x0`, `0xc`, `0x10`, `0x1c`, and masks such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
- Prefix distribution in this range is `CM1` heavy, then `CM2`, with additional `DSCL2`, `CNVC`, `DC`, and `DPP` register families.

Major visible register families:

- `CM1_CM_GAMCOR_RAMA_REGION_*` and `CM1_CM_GAMCOR_RAMB_*`: DPP1 gamma-correction RAM A/B region tables and RAM B start/end/offset fields. The chunk starts after the first field of region pair `20_21`, so the full region pair begins in the previous chunk.
- `CM1_CM_BLNDGAM_*`: DPP1 blend-gamma control, LUT index/data/control, RAM A/B start/end/offset fields, and two-region LUT segment tables.
- `CM1_CM_HDR_MULT_COEF`, `CM1_CM_DEALPHA`, and `CM1_CM_COEF_FORMAT`: DPP1 HDR multiplier, alpha handling, and coefficient-format selectors.
- `CM1_CM_SHAPER_*`: DPP1 shaper control, offsets/scales, LUT access, write-enable mask, RAM A/B start/end controls, and region tables.
- `CM1_CM_MEM_PWR_CTRL*` and `CM1_CM_MEM_PWR_STATUS*`: DPP1 color-management memory power force/disable/status fields for gamma, blend gamma, shaper, and HDR 3D LUT memories.
- `CM1_CM_3DLUT_*` and `CM1_CM_TEST_DEBUG_*`: DPP1 3D LUT mode/index/data/read-write-control/output normalization and offset fields, plus CM test debug index/data.
- `DPP_TOP1_*`: DPP1 top-level clock control, soft reset, CRC values/control, and host read rate fields.
- `DC_PERFMON12_*`: DPP1 performance-counter selection, mode, state, interrupt/ack/status, report count, and high/low value fields.
- `CNVC_CFG2_*` and `CNVC_CUR2_*`: DPP2 format converter and cursor fields, including surface pixel format, expansion mode, truncation/rounding, color keying, alpha LUT, pre-CSC matrices, pre-degamma/re-alpha, cursor enable/mode/pitch/2x magnification, cursor colors, and cursor floating-point scale/bias.
- `DSCL2_*`: DPP2 scaler coefficient RAM access, scaler mode, tap control, two-tap sharpening, manual replication, horizontal/vertical scale ratios and inits, black color, update/autocal, overscan, OTG blanking, recout/MPC sizing, line-buffer format/partitioning/counters, DSCL memory power, output-buffer control, and output-buffer memory power.
- `CM2_CM_*`: DPP2 color-management control, post-CSC and gamut-remap matrices, bias fields, gamma-correction control/LUT/RAM A/B region tables, and the beginning of blend-gamma control/LUT fields.

## Control Flow

There is no direct runtime control flow in this chunk. It is declarative register metadata used by AMD display driver code that performs MMIO register packing, updates, and reads.

The typical consuming flow is:

1. A DCN 3.1.6 source file includes this header together with the matching offset header.
2. Register-list macros or register helper calls refer to symbolic field names directly or through token-pasting.
3. Helper macros use the `__SHIFT` and `_MASK` pair to pack, update, clear, or extract one field in a 32-bit register.
4. The resulting MMIO operation programs DPP1/DPP2 color management, scaler, converter, cursor, perfmon, reset, CRC, or memory-power state.

Because this chunk only supplies field layout data, it can affect runtime behavior without containing branches itself. An incorrect mask or shift compiles cleanly but can make a consuming control path touch adjacent fields, misread status, or program a different hardware feature than intended.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these macros to mutate or inspect DPP1 and DPP2 display-pipe hardware state.
- Visible color state includes gamma-correction RAMs, blend-gamma RAMs, shaper RAMs, 3D LUTs, post-CSC matrices, gamut-remap matrices, per-channel biases, HDR multiplier, dealpha controls, and coefficient-format selectors.
- Visible converter/cursor/scaler state includes input pixel format, format expansion/round/truncation, color keying, pre-CSC matrices, cursor control and colors, scaler ratios and phases, tap selections, coefficient RAM access, output sizes, overscan, blanking, and line-buffer/output-buffer controls.
- Visible power/debug state includes CM/DSCL/line-buffer/output-buffer memory power force/disable/status bits, DPP soft reset bits, clock gate controls, CRC controls and values, host read throttling, CM test-debug access, and perfmon counters/interrupts.
- Many LUT region tables use repeated two-region packing: the even-numbered region uses low bits for LUT offset and segment count, while the odd-numbered region uses high bits. This repeated layout appears across gamma, blend-gamma, and shaper RAM A/B blocks.

## Dependencies

- This header is protected by the file-level `_dcn_3_1_6_SH_MASK_HEADER` include guard opened before this chunk and closed after later chunks.
- In-tree include sites found for this generated header are:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`
- The companion offset header, `dcn_3_1_6_offset.h`, supplies register addresses and base indices. This chunk supplies only bit layouts.
- Field macros are normally consumed by AMD display register-helper patterns such as `REG_FIELD`, `REG_UPDATE`, `REG_SET`, `REG_GET`, generated register lists, and DCN resource/DMUB setup code.
- Hardware semantics depend on the DCN 3.1.6 ASIC register database that generated this header. The generator and source database are not visible in this chunk.

## Risks And Invariants

- Generated-map fidelity is the main invariant. Manual edits to any shift or mask can silently corrupt MMIO field packing.
- Shift/mask pairs must remain consistent: each mask must cover the bit range implied by its shift and field width. The chunk has many dense repeated patterns where copy/paste mistakes are difficult to review manually.
- Macro names are part of the API. Token-pasting consumers depend on exact register and field spellings, including instance suffixes such as `CM1`, `DPP_TOP1`, `DC_PERFMON12`, `CNVC_CFG2`, `DSCL2`, and `CM2`.
- Instance numbering is easy to confuse. This chunk moves from DPP1 color-management/top/perfmon fields into DPP2 converter/scaler/color-management fields; substituting a `1`, `2`, or perfmon instance suffix incorrectly could compile but target the wrong pipe.
- LUT and region-table fields are dense and recurrent. A wrong mask in one repeated region entry can misalign LUT offsets or segment counts without obvious compile-time failure.
- Memory-power fields are adjacent and stateful. Mispacked force/disable/status fields can leave blocks powered unexpectedly, unavailable during programming, or reporting the wrong state.
- Perfmon and CRC/debug fields include clear, acknowledge, status, and interrupt-related bits. Wrong field packing can lose diagnostic data or create spurious status handling.
- The line range starts and ends inside register families, so chunk-local completeness checks must account for definitions that begin before line 17427 and continue after line 19938.

## Unresolved Cross-Chunk References

- Lines before 17427 contain the include guard, earlier DCN 3.1.6 register field families, and the beginning of `CM1_CM_GAMCOR_RAMA_REGION_20_21`; line 17427 starts with remaining masks for that existing region-pair block.
- Lines after 19938 contain the rest of `CM2_CM_BLNDGAM_LUT_CONTROL`, later `CM2_CM_BLNDGAM_RAMA/RAMB` fields, subsequent DCN 3.1.6 register field families, and the final `#endif`.
- The matching offset macros and register base addresses are outside this chunk, so absolute MMIO addresses cannot be derived from this report alone.
- The C code paths that consume these macros are outside the chunk. Field intent here is inferred from generated names and address-block comments, not from direct executable behavior in this slice.
- The authoritative generated-register source is not present, so this report cannot validate whether repeated masks, reserved gaps, and field widths are hardware-intentional beyond local consistency.
