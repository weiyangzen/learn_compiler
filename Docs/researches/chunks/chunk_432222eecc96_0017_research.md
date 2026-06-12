# Chunk Research: chunk_432222eecc96_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 39500-41924

## Scope

This chunk is a middle slice of a generated AMD DCN 3.0.2 register shift/mask header. It contains only C preprocessor constants, not functions, structs, declarations, or executable code. The constants describe bit positions (`__SHIFT`) and bit masks (`_MASK`) for display I/O registers used by the AMDGPU display core.

The requested range starts in the middle of `DIG3_HDMI_GENERIC_PACKET_CONTROL5` mask definitions and ends in the middle of `DP4_DP_MSE_SAT2`. Within the complete visible sections, it covers the tail of DIG3 HDMI/TMDS fields, the full DP3 DisplayPort block, several DIG4-side VPG/AFMT/DME/DIG/HDMI/TMDS blocks, and the beginning-to-middle of the DP4 DisplayPort block.

## APIs And Data Defined

- The chunk defines 2,165 preprocessor constants: 1,074 `__SHIFT` constants and 1,091 `_MASK` constants.
- These macros are compile-time register-field metadata. They are consumed by register helper macros elsewhere in the driver to compose, extract, and update hardware register fields.
- The symbols use the generated naming scheme `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- No exported C API is introduced here. Inclusion of this header provides macro names to DCN 3.0.2 display resource and hardware blocks.
- The file is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c` together with `dcn_3_0_2_offset.h`, tying these masks to the corresponding DCN 3.0.2 register offsets.

Major address/register groups visible in this chunk:

- DIG3 HDMI and TMDS: generic packet immediate-send/status fields, general control, generic packet line selection, HDMI double-buffer control, ACR N/CTS fields, AFMT clock gating, DIG back-end control, TMDS control characters, TMDS sync patterns, DC balancer control, lane enable, and force-disable fields.
- `dce_dc_dio_dp3_dispdec`: DP3 link control, pixel format, MSA colorimetry/misc/timing, video stream control, DPHY training/scrambling/CRC/fast-training, secondary-data packet controls, audio M/N fields, MST MSE rate/SAT fields, MSO controls, DSC controls, ALPM control, and GSP8-GSP11 controls.
- `dce_dc_dio_dig4_vpg_vpg_dispdec`: VPG4 generic packet access/data, GSP frame-update and immediate-update controls, generic status, memory power, ISRC access/data, and MPEG info registers.
- `dce_dc_dio_dig4_afmt_afmt_dispdec`: AFMT4 VBI/audio packet controls, audio info, IEC 60958 channel-status fields, audio CRC, ramp controls, AFMT status, infoframe control, audio source control, and memory power fields.
- `dce_dc_dio_dig4_dme_dme_dispdec`: DME4 control and memory control fields.
- `dce_dc_dio_dig4_dispdec`: DIG4 front-end control, output CRC, test/random patterns, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic-packet controls, HDMI GC/DB/ACR fields, AFMT clock control, DIG back-end controls, and TMDS fields.
- `dce_dc_dio_dp4_dispdec`: DP4 link, pixel, MSA, video, DPHY, CRC, fast-training, secondary-data, framing, audio M/N, packet, and the start of MST MSE SAT fields.

## Control Flow

There is no runtime control flow in this range. The effective control flow is indirect:

- DCN 3.0.2 resource initialization includes this mask header and the matching offset header.
- Display hardware modules use register access helpers to write or read registers by combining an offset macro with one or more field masks/shifts.
- Field writes typically compute `(value << SHIFT) & MASK`; field reads typically apply `MASK` and shift back down.
- Hardware state transitions, such as enabling HDMI generic packets, programming DP secondary data packets, triggering DPHY training, acknowledging CRC/fast-training events, or updating MST slot allocation tables, are driven by code outside this chunk using these constants.

The chunk itself has no branches, loops, side effects, storage duration, or initialization order.

## State And Data Effects

- These definitions are stateless at runtime. They generate no object code unless referenced by consuming code.
- Correct values are still state-critical: each mask/shift controls which bits are written in memory-mapped display registers.
- The macros describe several stateful hardware concerns:
  - HDMI packet state: send/continuous-send bits, immediate-send bits, pending bits, update locks, double-buffer pending/taken/clear bits, ACR packet controls, AVMUTE, metadata packet control, and infoframe scheduling.
  - DP link state: lane count, enhanced framing, pixel encoding, stream enable, VBID/NoVideo flags, DPHY enable/training/scrambling/CRC state, fast training state/acks, DSC, ALPM, MSO, and MST MSE allocation.
  - Audio state: AFMT clock gating/status, HDMI/DP audio packet controls, ACR N/CTS fields, DP secondary audio M/N readback, IEC 60958 channel-status fields, and audio CRC controls/results.
  - Packet memory/power state: VPG/AFMT/DME memory power fields and generic packet RAM access/index/data fields.

## Dependencies

- The constants depend on the matching register-offset definitions in `dcn_3_0_2_offset.h`; masks without the correct register addresses are not independently useful.
- The visible field names are part of AMD's generated ASIC register contract. Sibling headers for nearby DCN versions contain analogous names, indicating these macros are selected per ASIC generation.
- Downstream dependencies include AMD display register helper layers such as `reg_helper.h` and block-specific register lists/macros that map logical operations onto `mm...`/`reg...` offsets and `...__SHIFT`/`..._MASK` fields.
- The hardware dependency is the DCN 3.0.2 DIO/DIG/VPG/AFMT/DME/DP register layout. Any consuming code assumes these bit positions match the actual ASIC register specification.

## Risks And Invariants

- The chunk boundaries are not semantically independent. Line 39500 continues a `DIG3_HDMI_GENERIC_PACKET_CONTROL5` register group that began before this chunk, and line 41924 ends before all fields of `DP4_DP_MSE_SAT2` are visible.
- Mask/shift pairing is the primary invariant. Each field's mask must match its shift and width. A one-bit error can silently corrupt adjacent hardware fields.
- Register-instance consistency matters. DIG3 and DIG4, and DP3 and DP4, repeat many field layouts with different macro prefixes. Copying a field between instances with the wrong prefix or altered value could misprogram only one display link.
- The `_MASK` constants use `L` suffixes and include high-bit values such as `0xC0000000L` and `0x80000000L`. Consumers and tooling must preserve unsigned-style bit patterns and avoid signed interpretation bugs.
- Fields named `ACK`, `CLR`, `PENDING`, `STATUS`, `LOCK`, and `*_DB_*` likely have hardware side effects or strict sequencing when written. The header does not encode access permissions, write-one-to-clear behavior, timing, or polling requirements.
- Many HDMI/DP packet fields share compact bit lanes for repeated generic slots. Off-by-one mistakes in generated slot fields could cause the wrong infoframe or generic secondary packet slot to be sent.
- Since this is generated hardware metadata, manual edits are high risk unless regenerated from the authoritative register database and compared against the matching offset/header set.

## Unresolved Cross-Chunk References

- The beginning of `DIG3_HDMI_GENERIC_PACKET_CONTROL5` is before line 39500, so the full shift definitions and lower generic-packet masks for that register are outside this chunk.
- The rest of `DP4_DP_MSE_SAT2` and subsequent DP4 register fields continue after line 41924.
- Earlier chunks define prior DIG3, VPG3/AFMT3/DME3, and possibly earlier DP3/DIG3 register groups needed to understand the full per-instance layout.
- Later chunks are needed to complete the DP4 block and any remaining DIG/DP instances.
- The matching offset macros in `dcn_3_0_2_offset.h` are outside this source file and must be correlated to know actual MMIO addresses/base indices.
- The consuming register lists and helper calls that determine which of these fields are read, written, polled, or acknowledged are outside this chunk.
- The authoritative generation source for the mask values is not visible in this repository slice.
