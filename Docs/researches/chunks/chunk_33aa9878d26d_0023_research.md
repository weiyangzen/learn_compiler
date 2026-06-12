# Chunk Research: chunk_33aa9878d26d_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 54035-56478

## Scope

This chunk is a generated DCN 3.1.4 register shift/mask header slice. It defines C preprocessor constants for bit-field positions (`__SHIFT`) and field masks (`_MASK`) used by AMD display code when programming MMIO registers. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The range begins inside the tail of `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_STATUS`, includes the final `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_COUNT` field definitions, then covers HPO DP stream encoder 2 and 3 sub-blocks, MPCC0 through MPCC3 compositor blocks, and the first large portion of MPCC OGAM0 LUT/PWL state. It ends mid-register at `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_20_21`, after two shift definitions but before the remaining shifts and masks for that register.

## APIs And Data Defined

The public API surface is 2,128 `#define` constants. Each register field normally appears as a pair of macros:

- `<REGISTER>__<FIELD>__SHIFT`, the bit offset of the field.
- `<REGISTER>__<FIELD>_MASK`, the bit mask for the field in a 32-bit register value.

Major visible address blocks and macro families:

- `dce_dc_hpo_dp_stream_enc2_dispdec`: `DP_STREAM_ENC2_*` fields for HPO stream encoder 2 clock enable/status (`DP_STREAM_ENC_CLOCK_*`), pixel/audio mux source selection, clock-ramp FIFO enable/reset/status/calibration, and spare register access.
- `dce_dc_hpo_dp_stream_enc2_apg_apg_dispdec`: `APG2_*` audio packet generator fields for APG reset/enable, DP audio stream id, debug audio generation, ACP/audio-info source selection, audio CRC control/result, FIFO overflow status/clear, output-active status, memory power controls, and spare register.
- `dce_dc_hpo_dp_stream_enc2_dme_dme_dispdec`: `DME7_*` metadata engine fields for HUBP requestor id, engine enable, stream type, double-buffer pending/taken/clear/disable, missed-transmission status/clear, and DME memory power controls.
- `dce_dc_hpo_dp_stream_enc2_vpg_vpg_dispdec`: `VPG7_*` video packet generator fields for generic packet indexed byte access, generic packet frame/immediate update and pending bits for slots 0-14, generic packet status, VPG memory power, ISRC byte access, and MPEG info/update fields.
- `dce_dc_hpo_dp_sym32_enc2_dispdec`: `DP_SYM32_ENC2_*` fields for the HPO DP 32-symbol stream encoder: enable/reset, video FIFO, MSA double buffering and data words, pixel format, hblank sizing, GSP sideband packet controls 0-14, SDP stream/audio/metadata controls, MSA/VBID line controls, video stream enable/status, panel replay optimization, video CRC control/result/status, memory power, and spare register.
- The same HPO stream/APG/DME/VPG/SYM32 families repeat for stream encoder 3 as `DP_STREAM_ENC3_*`, `APG3_*`, `DME8_*`, `VPG8_*`, and `DP_SYM32_ENC3_*`.
- `dce_dc_mpc_mpcc0_dispdec` through `dce_dc_mpc_mpcc3_dispdec`: `MPCC0_*` through `MPCC3_*` fields for top/bottom source selection, OPP id, compositor mode and alpha/gain/background blending controls, stereo/mode controls, update lock selection/status, top/bottom gain values, background RGB/YCbCr components, OGAM memory power controls, and idle/busy/disabled status.
- `dce_dc_mpc_mpcc_ogam0_dispdec`: `MPCC_OGAM0_*` fields for output gamma control, LUT index/data/control, RAMA start/slope/base/end/offset controls, RAMA region descriptors for regions 0-33, and RAMB start/slope/base/end/offset controls plus RAMB region descriptors through the partial start of region 20-21.

Notable repeated field layouts:

- VPG frame/immediate update registers place update bits for generic packets 0-14 in bits 0-14 and pending bits in bits 16-30.
- `DP_SYM32_ENC[2-3]_SDP_GSP_CONTROL[0-14]` share the same fields: video/idle continuous transmission, one-shot trigger and position, double buffering, payload size, SOF reference, deadline missed/pending status, double-buffer pending, and a 16-bit transmission line number.
- MPCC0-3 have identical per-instance field layouts, with only the instance prefix changing.
- OGAM RAMA/RAMB region pair registers encode even/odd region LUT offsets and segment counts in the same positions: offset at bits 0 and 16, segment count at bits 12 and 28.

## Control Flow

There is no runtime control flow in this chunk. The control relationship is compile-time macro expansion:

1. DCN314 display sources include `dcn_3_1_4_offset.h` and this matching `dcn_3_1_4_sh_mask.h`.
2. Register-list and field-list macros paste register and field names into the `__SHIFT` and `_MASK` symbols defined here.
3. Static register, shift, and mask tables are initialized for hardware blocks such as HPO stream encoders, VPG, APG, and MPCC.
4. Runtime driver code uses those tables through register helper macros to compose read-modify-write values for hardware registers.

Concrete consumers visible in this repository include `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`, which builds `hpo_dp_se_shift`/`hpo_dp_se_mask` from `DCN3_1_HPO_DP_STREAM_ENC_MASK_SH_LIST`, `vpg_shift`/`vpg_mask` from `DCN31_VPG_MASK_SH_LIST`, and `apg_shift`/`apg_mask` from `DCN31_APG_MASK_SH_LIST`.

## State

The macros describe hardware register state rather than owning software state. The visible state domains are:

- HPO DP stream state: clock gates, stream input muxing, audio muxing, FIFO reset/active/error/calibration status, symbol encoder enable/reset, video stream enable/status, and CRC status.
- Sideband packet state: VPG generic packet data slots, GSP frame/immediate update pending bits, SDP/GSP transmission triggers, audio packet enables, metadata packet double-buffering and line selection.
- Audio packet generator state: APG enable/reset, DP audio stream id, debug-generation channel masks, CRC counters/results, audio/HBR enable status, FIFO overflow status and clear bit, and memory power state.
- Metadata engine state: DME enable, HUBP requester id, DB pending/taken state, DB disable, missed-transmission status, and memory power state.
- MPC compositor state: MPCC routing, blending mode, alpha/gain/background values, stereo mode/polarity state, update lock status, memory power state, and idle/busy/disabled status.
- OGAM state: LUT host/index/data access, active/current OGAM mode/select bits, PWL disable, RAMA/RAMB piecewise-linear region starts, slopes, bases, ends, offsets, LUT offsets, and segment counts.

Fields ending in `_STATUS`, `_PENDING`, `_DONE`, `_CURRENT`, `_ACTIVE`, `_BUSY`, `_IDLE`, `_DISABLED`, or `_PWR_STATE` are likely readback/status fields. Fields ending in `_CLEAR` or `_CLR` are likely write-one-to-clear or explicit clear controls, but the exact semantics are not documented in this header.

## Dependencies

This chunk depends on the matching offset header for register addresses and base indexes. The `*_sh_mask.h` macros alone only define bit positions and masks; usable MMIO access also requires symbols from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`.

The definitions are consumed indirectly through display block headers and helper macros, especially:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`, which includes this file and instantiates DCN314 register, shift, and mask tables.
- HPO DP stream encoder code using `DCN3_1_HPO_DP_STREAM_ENC_MASK_SH_LIST`.
- VPG/APG creation paths using `DCN31_VPG_MASK_SH_LIST` and `DCN31_APG_MASK_SH_LIST`.
- MPC/OGAM code paths using MPCC and `MPCC_OGAM0_*` field lists, with similar field references visible in `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.h`, `dcn32_mpc.h`, and `dcn42_mpc.h`.

There is also an instance-mapping dependency visible in DCN314 resource setup: VPG register blocks for HPO DP use VPG[6] through VPG[9] for HPO_DP[0] through HPO_DP[3], while APG[0] through APG[3] map directly to HPO_DP[0] through HPO_DP[3]. In this chunk, `VPG7`/`APG2` and `VPG8`/`APG3` therefore correspond to different HPO instance numbering schemes.

## Risks

- Generated-header correctness is critical: a wrong shift or mask silently programs the wrong hardware bits. The code type-checks as ordinary integer macros, so many errors would only surface as display, audio, metadata, CRC, or power-management failures.
- The chunk contains many repeated per-instance blocks. Copy-generation mistakes could leave one instance mismatched while neighboring instances appear correct.
- Partial chunk boundaries are risky for research and automated extraction. Line 54035 starts after the `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_STATUS` comment and field context, and line 56478 ends before the full `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_20_21` field set.
- Status/clear bits such as APG FIFO overflow clear, DME DB taken clear, metadata missed clear, CRC done clear, and GSP pending/status bits require correct write semantics in runtime code. This header gives bit positions only, not whether bits are read-only, write-one-to-clear, self-clearing, or latched.
- Several fields are wide packed values, including full 32-bit MSA data, 16-bit line numbers, 18/19-bit LUT data and gamma values, and 9-bit LUT offsets. Callers must pre-shift and mask values through helpers rather than writing raw unbounded values.
- The HPO mapping comment says VPG uses offset index 5-8 while actually mapping to VPG instances 6-9. Consumers that assume textual prefix numbering directly matches HPO instance numbering can address the wrong packet generator.

## Unresolved Cross-Chunk References

- The `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_STATUS` register begins before this chunk. Its comment and earlier context are outside the requested range, while this chunk only shows `CRC_DONE` and `CRC_VALUE` shift/mask definitions plus the following `CRC_COUNT`.
- `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_20_21` continues after this chunk. Lines 56477-56478 define only `REGION20_LUT_OFFSET__SHIFT` and `REGION20_NUM_SEGMENTS__SHIFT`; the `REGION21` shifts and all masks for this register are outside the range.
- MPCC OGAM0 appears to start here but does not include all surrounding MPCC OGAM registers in the file. Earlier gamut-remap or later remaining RAMB region definitions may be needed for a complete OGAM register contract.
- Runtime semantics for field values, enumerations, reset values, and access types are not present in this generated mask header. They must be resolved from hardware documentation or the display block code that writes these fields.
