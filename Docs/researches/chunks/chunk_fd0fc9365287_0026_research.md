# Chunk Research: chunk_fd0fc9365287_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 62252-64715

## Scope

This chunk is a generated AMD DCN 4.2.0 register shift/mask header slice. It contains only preprocessor constants and register grouping comments: 2,087 `#define` lines and 369 `//` comment lines in the requested range. There are no functions, types, variables, include directives, conditionals, or executable statements.

The range starts in the middle of `MPCC_MCM2_MPCC_MCM_SHAPER_RAMA_REGION_32_33`, exposing only the final two mask definitions for region 33. It then covers the rest of the MPCC MCM2 color-management fields, a complete MPCC MCM3 color-management block, MPC global configuration/status fields, HPO HDMI stream encoder fields, and most of the HPO HDMI TB encoder packet-control fields. The range ends at the first shift definition for `HDMI_TB_ENC_GENERIC_PACKET_CONTROL2`, so that final register's remaining fields continue in the next chunk.

## APIs And Data Contract

The exposed API is a large set of C preprocessor symbols used by AMD register helper macros. Names follow the generated convention:

- `REGISTER__FIELD__SHIFT`: low-bit position of `FIELD` within `REGISTER`.
- `REGISTER__FIELD_MASK`: already-positioned mask for `FIELD`.

Consumers are expected to combine these with companion register address definitions and token-pasting helpers such as `REG_SET`, `REG_GET`, `REG_SET_N`, `FN`, `FD`, or CGS-style field helpers. This file supplies field layout metadata only; it does not provide MMIO addresses, access functions, or sequencing rules.

Representative register families in this chunk include:

- `MPCC_MCM2_MPCC_MCM_SHAPER_RAMB_*`, `MPCC_MCM2_MPCC_MCM_3DLUT_*`, `MPCC_MCM2_MPCC_MCM_1DLUT_*`, gamut remap, memory power, and fast-load fields.
- `MPCC_MCM3_MPCC_MCM_*` and `MPCC_MCM3_MPC_MCM_*`, mirroring the same shaper, 3D LUT, 1D LUT, gamut remap, memory power, and fast-load schema for MPCC MCM instance 3.
- `MPC_*` global fields for clock gating, soft reset, CRC control/results, pending update status, vupdate lock sets, HUBP 3DLUT fast-load config, and DWB muxing.
- `HDMI_STREAM_ENC_*` fields for stream encoder clocks, input muxing, clock-ramp FIFO status/control, and audio input/APG clock control.
- `HDMI_TB_ENC_*` fields for HDMI transport block enable/reset, pixel format, ACR/VBI/GC packets, and generic packet channels 0 through 14.

The constants are numeric bitfield contracts. A mismatch between a shift and its mask, or a typo in the generated register/field token, can either break macro expansion at compile time or silently pack values into the wrong hardware bits.

## Control Flow

There is no local control flow. All behavior is supplied by external driver code that includes this header. The implied runtime flow is:

1. A DCN 4.2 display path chooses an MPCC/MPC/HPO HDMI register address from a companion address header.
2. A register helper expands a register and field token into this chunk's `__SHIFT` and `_MASK` constants.
3. The helper composes, extracts, or read-modify-writes a register value.
4. Hardware state changes in color-management LUTs, gamut remap matrices, MPC status/control logic, or HDMI stream/packet encoder blocks.

This chunk does not encode ordering, locking, polling, delays, reset completion waits, update-lock protocol, or error handling.

## State And Semantics

The state described here is hardware register layout, not software storage.

The MPCC MCM2 portion covers the tail of shaper RAM A metadata, full shaper RAM B breakpoint/region metadata, 3D LUT indexing/data/read-write controls, 1D LUT controls and RAM A/RAM B piecewise-linear regions, first and second gamut remap coefficient matrices, memory power controls, and 3D LUT fast-load status. Region registers use repeated paired-region fields: a lower region's LUT offset and segment count at low bits, and the next region's offset and segment count at higher bits. LUT and matrix registers commonly split 16-bit values across lower and upper halfwords.

The MPCC MCM3 portion mirrors the color-management model for another MPCC MCM instance. It starts at an `addressBlock: dce_dc_mpc_mpcc_mcm3_dispdec` comment and includes shaper control/offset/scale/index/data/write-enable fields, shaper RAM A/RAM B region metadata, 3D LUT controls/data, 1D LUT controls/data, first and second gamut remap matrices, memory power controls, and fast-load select/status fields.

The MPC configuration portion starts at `addressBlock: dce_dc_mpc_mpc_cfg_dispdec`. It represents global MPC state: display clock gate disable bits for pipes 0-3, soft-reset bits for MPCC/SFR/SFT/global MPC blocks, CRC enable/source/update-lock/result fields, DPP/OPP/MPCC/DWB pending status, vupdate lock set bits for sets 0-3, HUBP0-HUBP3 3DLUT fast-load mode/format/bias/scale, and DWB0 mux selection/status.

The HPO HDMI stream encoder portion describes clock and FIFO state: stream/APG clock enables and clock-domain status bits, input mux source selection, FIFO enable/reset/pixel-format/status/error fields, FIFO level calibration and read-start fields, and audio source/APG clock controls.

The HPO HDMI TB encoder portion describes packetization state: encoder enable/reset/done, deep-color depth, pixel encoding, DSC mode, packet-per-line/island limits, ACR send/continuous/source/auto-send/N-multiple/audio-priority bits, VBI packet sends and line references for GC/ISRC/ACP/audio info, GC AVMUTE/default-phase/active status, and generic packet controls. `HDMI_TB_ENC_GENERIC_PACKET_CONTROL0` fully covers generic packet slots 0-7 with `SEND`, `CONT`, `LOCK_EN`, and `LINE_REFERENCE` bits. `CONTROL1` fully covers slots 8-14 with the same four-bit per-slot pattern, ending before slot 15 because this hardware block exposes channels 0-14 here.

Field names indicate hardware side effects where consumer code writes them:

- `*_EN`, `*_DIS`, `*_FORCE`, `*_RESET`, `*_RESET_DONE`, and clock fields affect enable/reset/power sequencing.
- `*_CURRENT`, `*_STATUS`, `*_DONE`, `*_PENDING`, `*_ERROR`, and CRC result fields are readback/status-oriented.
- LUT index/data/write-enable and fast-load fields control color table programming.
- Gamut remap coefficient fields carry matrix values for color conversion.
- HDMI packet fields control sideband packet emission and line placement.

## Dependencies

This chunk depends on the rest of `dcn_4_2_0_sh_mask.h` for file guards, licensing, earlier and later register groups, and complete generated context. It also depends on companion DCN 4.2.0 address headers for actual register offsets or indices; this `_sh_mask` file does not define where registers live.

Visible address-block comments identify three local hardware namespaces:

- `dce_dc_mpc_mpcc_mcm3_dispdec`
- `dce_dc_mpc_mpc_cfg_dispdec`
- `dce_dc_hpo_hdmi_stream_enc0_dispdec`
- `dce_dc_hpo_hdmi_tb_enc0_dispdec`

MPCC MCM2 continues from an address block opened before this chunk. MPCC MCM3 mirrors the MCM2 schema, so shared consumer code may depend on macro-name regularity across MPCC instances. The HDMI stream encoder and TB encoder fields likely pair with HPO HDMI encoder programming code outside this header.

## Risks And Edge Cases

- The chunk boundaries split register groups. The first two lines are only masks for `MPCC_MCM2_MPCC_MCM_SHAPER_RAMA_REGION_32_33`, and the final line is only the first shift for `HDMI_TB_ENC_GENERIC_PACKET_CONTROL2`.
- Generated repetition is high. A one-token difference between `MPCC_MCM2`, `MPCC_MCM3`, `MPCC_MCM`, and `MPC_MCM` can select a different hardware instance or matrix register while still compiling.
- Shift/mask pairs must remain aligned. For example, many packed 16-bit coefficient/data fields use shifts `0x0`/`0x10` with masks `0x0000FFFFL`/`0xFFFF0000L`; high-bit flags use masks such as `0x80000000L`.
- Some field names themselves end in `_MASK`, producing generated names such as `...WRITE_EN_MASK__SHIFT` and `...WRITE_EN_MASK_MASK`. These are intentional field-name expansions, but they are easy to confuse with the `_MASK` suffix convention.
- Control/status fields do not encode access semantics. The header cannot say whether a status bit is sticky, self-clearing, read-only, write-one-to-clear, or requires polling.
- Reset, memory power, clock, fast-load, CRC update-lock, FIFO calibration, and HDMI packet fields likely have sequencing constraints outside this chunk. Treating them as independent toggles in consumer code can cause underflow, stale LUT data, invalid packet timing, or missed reset completion.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks with an `L` suffix should be used as register bit patterns, not signed arithmetic values.
- The header has no local validation that masks are contiguous, fit the declared shift, avoid reserved bits, or match the hardware specification.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the `MPCC_MCM2_MPCC_MCM_SHAPER_RAMA_REGION_32_33` comment and its region 32 shift/mask definitions plus region 33 shift definitions.
- The MPCC MCM2 address-block comment and earlier shaper RAM A, shaper control, offset, scale, and LUT write-enable context are before this range.
- The next chunk is needed for the rest of `HDMI_TB_ENC_GENERIC_PACKET_CONTROL2`, including immediate-send pending fields and masks for generic packet channels.
- Companion address headers are needed to map every visible `REGISTER` token to an actual DCN 4.2 register address or indirect index.
- Runtime consumers are outside this slice, so programming order for color LUT loads, gamut remap updates, memory power transitions, CRC locking, vupdate locks, HDMI FIFO reset/calibration, and packet sends cannot be proven here.
- The hardware register generator or source specification that produced these constants is not visible in this chunk, so semantic meaning beyond field names and bit positions remains externally defined.
