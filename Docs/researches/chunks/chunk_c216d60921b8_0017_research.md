# Chunk Research: chunk_c216d60921b8_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`

Line range: 39779-42195

## Scope

This chunk is part of a generated AMD DCN 3.1.2 register shift/mask header. It does not define functions, structs, or executable control flow. Its public surface is a large set of C preprocessor constants used by AMD display code to pack, extract, and test hardware register bitfields.

The slice contains 2,164 `#define` constants. Naming follows the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the raw register mask.

Consumers combine these macros with the matching register address definitions from `dcn_3_1_2_offset.h`, usually through AMD display register helper macros.

## API Surface

The first visible block continues `DIG4_HDMI_GC`. The chunk starts at `DIG4_HDMI_GC__HDMI_PACKING_PHASE_OVERRIDE__SHIFT`, while the earlier `DIG4_HDMI_GC` shift definitions for AVMUTE/default phase/packing phase are in the preceding chunk. Visible `DIG4` HDMI/TMDS/DIG backend definitions include:

- `DIG4_HDMI_GC`, generic-packet line selectors, double-buffer control, ACR programmed/status CTS and N fields, and AFMT audio clock control.
- `DIG4_DIG_BE_CNTL`, `DIG4_DIG_BE_EN_CNTL`, `DIG4_DIG_VERSION`, and `DIG4_FORCE_DIG_DISABLE`.
- `DIG4_TMDS_*` controls for TMDS sync phase, control-character output, feedback selection/delay, stereo sync selection, sync character patterns, control bits, DC balancer, and generated control patterns.

The chunk then defines repeated AFMT audio formatter bitfields for `AFMT0` through `AFMT4`, each under address blocks such as `dce_dc_dio_dig0_afmt_afmt_dispdec`. Each AFMT instance has the same register families:

- VBI and audio packet controls.
- audio info words `AFMT_AUDIO_INFO0/1`.
- IEC 60958 channel status words `AFMT_60958_0/1/2`.
- audio CRC control/result and status bits.
- ramp control words.
- infoframe control and interrupt status.
- audio source control and memory power state bits.

The chunk also defines `DME0` through `DME4` metadata engine registers:

- `DME*_DME_CONTROL` includes enable, stream type, field select, MTP keepout, metadata hub request, request priority, memory select, frame capture, line number, and clock select fields.
- `DME*_DME_MEMORY_CONTROL` includes power-down select, light-sleep disable/force, and power-state fields.

For video packet generation, the chunk defines repeated `VPG0` through `VPG4` register fields:

- `VPG*_VPG_GENERIC_PACKET_ACCESS_CTRL` and `VPG*_VPG_GENERIC_PACKET_DATA` expose indexed access to generic packet bytes.
- `VPG*_VPG_GSP_FRAME_UPDATE_CTRL` and `VPG*_VPG_GSP_IMMEDIATE_UPDATE_CTRL` expose update and pending bits for generic packets 0-14. Each block has 60 macros: 15 shift macros for requests, 15 shift macros for pending bits, and matching masks.
- `VPG*_VPG_GENERIC_STATUS` reports generic-packet lock/conflict state and clears conflict.
- `VPG*_VPG_MEM_PWR` exposes GSP memory light-sleep and power-state fields.
- `VPG*_VPG_ISRC1_2_ACCESS_CTRL`, `VPG*_VPG_ISRC1_2_DATA`, `VPG*_VPG_MPEG_INFO0`, and `VPG*_VPG_MPEG_INFO1` expose indexed ISRC and MPEG info packet payload fields.

The last visible family begins `DP_AUX0`, covering the first DisplayPort AUX channel:

- `DP_AUX0_AUX_CONTROL` exposes transaction command, address-only flag, length, delay, timeout, HPD select, and reset fields.
- `DP_AUX0_AUX_SW_CONTROL`, `DP_AUX0_AUX_ARB_CONTROL`, and `DP_AUX0_AUX_INTERRUPT_CONTROL` expose software/hardware AUX mode, arbitration request/grant, and interrupt enable/status/ack fields.
- `DP_AUX0_AUX_SW_STATUS` and `DP_AUX0_AUX_LS_STATUS` expose completion, request, timeout, overflow, HPD disconnect, partial-byte, non-AUX mode, invalid framing, receive detect, reply byte count, arbitration, CP IRQ, and update/ack status fields.
- `DP_AUX0_AUX_SW_DATA` and `DP_AUX0_AUX_LS_DATA` expose indexed AUX data payload bytes.
- `DP_AUX0_AUX_DPHY_*` expose TX/RX physical timing, receive windows, thresholds, TX/RX state, and measured half-symbol period fields.
- `DP_AUX0_AUX_GTC_SYNC_*` begins GTC sync control, error threshold, and controller status fields. The chunk ends before the full `DP_AUX0_AUX_GTC_SYNC_CONTROLLER_STATUS` mask set and before the following `DP_AUX0_AUX_GTC_SYNC_STATUS` register.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time substitution:

1. DCN 3.1 code includes this generated mask header.
2. Register helper macros or inline accessors reference a register address macro and one or more `__SHIFT`/`_MASK` constants.
3. The C preprocessor substitutes the constants, allowing the compiled driver to read or write individual hardware fields.

The repeated instance numbering (`DIG4`, `AFMT0`-`AFMT4`, `DME0`-`DME4`, `VPG0`-`VPG4`, `DP_AUX0`) implies downstream control paths select a physical display block or pipe instance elsewhere. This chunk only supplies field encodings for those paths.

## State Model

The state represented here is hardware register state, not C memory state. Important state categories visible in this slice include:

- HDMI/TMDS state for DIG4, including AVMUTE, packing phase, ACR audio clock regeneration values, double-buffer lock/pending/taken bits, TMDS control symbols, and DC-balancer controls.
- AFMT per-instance audio formatter state, including packet enable/update state, IEC 60958 channel status metadata, CRC generation/checking, ramp generation, source selection, interrupt state, and memory power state.
- DME per-instance metadata engine state, including enable/source selection, hub request behavior, memory selection, frame capture behavior, and memory power state.
- VPG per-instance generic packet state, including indexed packet data storage, frame or immediate update requests, pending flags, lock/conflict status, ISRC payload, MPEG info payload, and GSP memory power state.
- DP AUX0 transaction, arbitration, interrupt, link-service, software status, data buffer, DPHY timing, and GTC sync controller state.

Status and pending fields are especially important because many are write-clear or handshake-style fields in hardware access paths. The header itself does not say which bits are read-only, write-one-to-clear, or sticky; that semantic must come from register documentation or caller behavior in adjacent driver code.

## Dependencies

This header depends on the include guard declared earlier in the file and on the broader generated register model:

- Matching address/register macros are expected from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`.
- The chunk is included by DCN 3.1 display code found in `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`.
- The macro naming and value layout must match generated register lists for DCN 3.1.2 silicon. It also implicitly depends on AMD display helper macros that expect the `REG__FIELD__SHIFT` and `REG__FIELD_MASK` naming convention.

The visible values are plain integer constants, many with an `L` suffix for masks. They require no runtime library dependency.

## Risks

- Because this is generated hardware ABI data, any wrong shift or mask silently targets the wrong register bits. That can affect display bring-up, audio packet programming, infoframe transmission, AUX transactions, or power-management behavior.
- The chunk contains highly repetitive per-instance blocks. Copy-generation errors can be hard to notice because `AFMT0`-`AFMT4`, `DME0`-`DME4`, and `VPG0`-`VPG4` are intentionally near-identical while still mapping to different physical blocks.
- The slice starts and ends inside register families. A chunk-only reader could miss required companion macros for `DIG4_HDMI_GC` before line 39779 and `DP_AUX0_AUX_GTC_SYNC_CONTROLLER_STATUS` after line 42195.
- Status/ack/pending fields such as AUX interrupt acknowledgements, VPG update pending bits, HDMI DB taken/clear bits, and GTC sync error acknowledgements may have side-effect semantics in hardware. The mask header does not encode access direction or clear behavior.
- Several blocks expose indexed data windows (`VPG*_GENERIC_PACKET_DATA`, `VPG*_ISRC1_2_DATA`, `DP_AUX0_AUX_*_DATA`). Caller code must coordinate index fields and data fields correctly; these macros alone do not enforce ordering.
- The values are not type-safe. Accidentally mixing macros from different instances or register families can compile if the helper layer does not validate register/field pairing.

## Unresolved Cross-Chunk References

- Lines immediately before this chunk contain the earlier `DIG4_HDMI_GC` shift macros and all of `DIG4_HDMI_GENERIC_PACKET_CONTROL5`; this chunk only sees the tail of `DIG4_HDMI_GC`.
- The chunk likely sits after earlier `DIG0`-`DIG3` HDMI/TMDS blocks. Whole-file synthesis should compare `DIG4` with those earlier instances to detect intentional instance-specific differences.
- The chunk ends before `DP_AUX0_AUX_GTC_SYNC_CONTROLLER_STATUS__AUX_GTC_SYNC_MAX_DEFINITE_ERR_REACHED_ACK_MASK`, `DP_AUX0_AUX_GTC_SYNC_CONTROLLER_STATUS__AUX_GTC_SYNC_CTRL_STATE_MASK`, and the following `DP_AUX0_AUX_GTC_SYNC_STATUS` block. Those companion definitions are required for a complete DP AUX0 GTC sync picture.
- Later chunks likely contain `DP_AUX1` or additional AUX/channel instances, depending on the generated file layout. The final merged report should reconcile whether this file defines all AUX channels and whether instance patterns remain consistent.
