# Chunk Research: chunk_b889a27d7b60_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 39786-42196

## Scope

This chunk is a generated DCN 3.1.6 register shift/mask header slice. It contains only C preprocessor `#define` constants and address-block comments; there are no functions, structs, enums, executable statements, or include-guard boundaries in this range.

The range starts in the middle of `DP4_DP_DPHY_SCRAM_CNTL`, after that register's comment and first two shift definitions, and then covers the remainder of a large `DP4` DisplayPort encoder block. It continues through the full visible `DIG4` digital/HDMI/TMDS block, repeated `AFMT0` through `AFMT4` audio formatter blocks, `DME0` and `DME1` metadata-engine blocks, the complete visible `VPG0` video packet generator block, and the beginning of the `VPG1` packet generator block. It ends in the middle of `VPG1_VPG_GSP_FRAME_UPDATE_CTRL`, after `VPG_GENERIC4_FRAME_UPDATE_MASK`.

The chunk has 2,167 visible `#define` lines. The public surface is the generated macro API used by display driver code to encode and decode bitfields in memory-mapped display registers.

## APIs And Data Defined

- Every macro follows the generated `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` convention. Consumers combine these with field helper macros such as `FD(...)`, `REG_SET`, `REG_UPDATE`, `REG_GET`, and register-table macros.
- The `*_SHIFT` constants define least-significant bit positions. The corresponding `*_MASK` constants define the bit coverage in the 32-bit register word, using `L`-suffixed hexadecimal literals.
- The visible `DP4` block exposes fields for DisplayPort PHY scrambler and CRC controls, MST CRC status, fast training, secondary-data-packet enable/framing/audio counters, MSE/SAT/MSO controls, MSA timing and VBID overrides, DSC mode and bytes-per-pixel, double-buffer control, ALPM, metadata packet transmission, and GSP8-GSP11 packet controls/status.
- The `DIG4` block exposes the fourth digital front/back end's source selection, stereo sync, start/bypass/pixel-select controls, Dolby Vision flags, output CRC, FIFO status, HDMI packet controls, generic packet send/continue/line/update-lock fields, HDMI audio clock regeneration values, HDMI double-buffering, AFMT clock gating, back-end enable/mode/HPD selection, and TMDS pattern/control-character/DC-balance controls.
- The `AFMT0` through `AFMT4` blocks are repeated per-DIG audio formatter definitions. Each instance has the same field layout for VBI packet control, audio packet layout/channel/stream selection, audio infoframe payload fields, IEC 60958 channel-status fields, audio CRC controls/results, ramp test controls, AFMT status/ack bits, source selection, and AFMT memory power state.
- The `DME0` and `DME1` blocks define metadata-engine control and memory-power fields: HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable, transmission-missed status/clear, memory power force/disable/state, and default low-power state.
- The `VPG0` block defines generic packet data access, 15 generic-stream-packet frame-update bits, 15 immediate-update bits, matching pending bits, generic lock/conflict status, VPG memory power, ISRC data access, and MPEG infoframe payload/update fields.
- The `VPG1` block begins with generic packet access/data fields and the first part of frame-update control for generic packets 0-14. Only the trigger shifts, pending shifts, and masks for generic packets 0-4 are inside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants consumed by display code when building register descriptors and read-modify-write operations.

The usual consuming flow is:

1. DCN 3.1.6 display code includes `dcn_3_1_6_sh_mask.h` with the matching offset header.
2. Register-table macros name a register and field, then paste tokens into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
3. MMIO helper code reads or writes the register address supplied by the offset header and uses the shift/mask constants from this header to preserve or update only the target field.

The chunk can affect runtime behavior only indirectly. If a field mask or shift is wrong, later driver code may program the wrong bits for link training, secondary-data-packet scheduling, audio formatting, HDMI packet generation, metadata handling, or VPG/DME double-buffering.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Constants in the `DP4` portion describe state for DisplayPort link/PHY operation, MST slot allocation, secondary data packets, DSC, ALPM, metadata packets, double-buffering, and GSP packet scheduling.
- Constants in the `DIG4` portion describe state for a digital encoder instance: input routing, enable state, FIFO health, output CRC, HDMI packetization, TMDS signaling, ACR N/CTS data, generic-packet double-buffering, and clock/power-visible status bits.
- Constants in the `AFMT0` to `AFMT4` portions describe HDMI/DP audio formatter state: audio channel layout, stream ID, IEC 60958 channel status, infoframe payload bytes, audio sample send/test controls, FIFO overflow acknowledgement, CRC measurement, source selection, and memory power state.
- Constants in the `DME0` and `DME1` portions describe metadata-engine ownership, enablement, stream type, double-buffer handoff, missed-transmission flags, and local memory power.
- Constants in the `VPG0` and visible `VPG1` portions describe packet RAM indexing, packet payload bytes, generic-packet update triggers and pending status, lock/conflict state, ISRC/MPEG info data, and VPG memory power.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this generated mask header for DCN 3.1.6 resource setup.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` also includes this header for DCN 3.1.6 DMUB-side register definitions.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`; this chunk provides only bit positions and masks, not register addresses.
- Display helper macros in `sources/linux/drivers/gpu/drm/amd/display/dc/dm_services.h` define `FD(reg_field)` as the token-pasting bridge from a field name to its `__SHIFT` and `_MASK` macros.
- Instance register maps such as `dcn31_vpg.h`, AFMT, DIG, HDMI, DP, and DME implementation code depend on these generated names remaining exact across ASIC variants and instance prefixes.

## Risks And Invariants

- Exact generated-register-map fidelity is the main invariant. A one-bit shift or mask error can compile cleanly while causing MMIO read-modify-write helpers to touch the wrong hardware bits.
- Shift and mask pairs must stay consistent. For example, fields packed as byte lanes, 16-bit line numbers, 15-entry generic-packet bitsets, and high-bit acknowledgement flags rely on matching positions between `__SHIFT` and `_MASK`.
- Repeated instance blocks must remain numerically identical where the hardware layout is repeated and must retain the correct instance prefix. `AFMT0` through `AFMT4` and `DME0`/`DME1` are especially vulnerable to copy/paste or generation drift that would still compile but bind the wrong instance field.
- Several fields are status/acknowledge or clear-on-write style by naming, such as `*_ACK`, `*_CLR`, `*_PENDING`, `*_TAKEN`, `*_MISSED`, and `*_DEADLINE_MISSED`. Consumers must preserve the intended write semantics; treating these as ordinary configuration bits can drop events or leave stale status.
- Generic packet update controls use dense bitsets for packets 0-14. Off-by-one errors in these fields would route updates or pending checks to the wrong generic packet slot.
- Some names preserve generated spelling, such as `VPG_GENERIC_CONFLICT_OCCURED`. Correcting spelling would break token-pasting consumers even though the original word is misspelled.
- This chunk is not a standalone header segment. It starts and ends mid-register, so local completeness checks must account for neighboring chunks.

## Unresolved Cross-Chunk References

- Lines before 39786 contain the `DP4_DP_DPHY_SCRAM_CNTL` comment plus `DPHY_SCRAMBLER_DIS__SHIFT` and `DPHY_SCRAMBLER_ADVANCE__SHIFT`; this chunk only contains the remaining two shifts and all four visible masks for that register.
- Lines after 42196 contain the rest of `VPG1_VPG_GSP_FRAME_UPDATE_CTRL`, including masks for generic packets 5-14 and frame-update-pending masks, plus the rest of the `VPG1` block.
- The source generator or hardware register database is outside this chunk, so the authoritative reason for any field gaps, reserved bits, and per-ASIC differences cannot be verified here.
- The offset/base definitions needed to turn these fields into absolute MMIO accesses are in the matching offset header and generated base-address tables outside this requested range.
- Runtime semantics for status, clear, pending, double-buffer, and packet-send fields depend on the surrounding DP/DIG/AFMT/DME/VPG driver code and hardware documentation, not on this macro-only chunk.
