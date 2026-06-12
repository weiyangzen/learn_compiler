# Chunk Research: chunk_ff5f85ea3049_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 39389-41795

## Scope

This chunk is a generated AMD DCN 3.1.4 register shift/mask header segment. It contains only C preprocessor constants: no functions, structs, variables, executable statements, loops, or branches.

The range starts inside the `VPG1_VPG_GSP_FRAME_UPDATE_CTRL` mask list, then covers the rest of DIG1 VPG generic packet fields, full DIG1 AFMT audio packet fields, DIG1 DME metadata fields, DIG1 DIG/HDMI/TMDS fields, and a large DP1 DisplayPort block. It then begins the corresponding DIG2 VPG, AFMT, DME, DIG, and HDMI definitions. The chunk ends inside `DIG2_HDMI_GENERIC_PACKET_CONTROL0`, after the first few generic packet mask definitions.

## API Surface

The exported API is the generated macro namespace consumed by AMDGPU display register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This chunk defines 2,169 macros across 148 visible register names. The visible address blocks are:

- `dce_dc_dio_dig1_vpg_vpg_dispdec`, continued from the previous chunk.
- `dce_dc_dio_dig1_afmt_afmt_dispdec`.
- `dce_dc_dio_dig1_dme_dme_dispdec`.
- `dce_dc_dio_dig1_dispdec`.
- `dce_dc_dio_dp1_dispdec`.
- `dce_dc_dio_dig2_vpg_vpg_dispdec`.
- `dce_dc_dio_dig2_afmt_afmt_dispdec`.
- `dce_dc_dio_dig2_dme_dme_dispdec`.
- `dce_dc_dio_dig2_dispdec`, continued into the next chunk.

The DIG1 VPG block exposes generic packet data, frame-update and immediate-update request/pending bits for generic slots 0-14, lock/conflict status, memory power state, ISRC1/2 indexed data, and MPEG infoframe bytes/update fields. The start of the `VPG1_VPG_GSP_FRAME_UPDATE_CTRL` register is outside this chunk; this chunk has the latter mask entries plus the complete immediate-update register.

The AFMT1 and AFMT2 blocks define HDMI/DP audio formatting fields: VBI packet audio limits, audio layout/channel enable and DP stream ID, HDMI audio infoframe payload bytes, IEC 60958 channel-status fields, audio CRC control/result, ramp test controls, AFMT status/acknowledge bits, audio sample send/test controls, infoframe source/update, audio source selection, and AFMT memory power control. `AFMT*_AFMT_INTERRUPT_STATUS` appears only as a register comment with no visible field macros.

The DME1 and DME2 blocks define metadata engine control and memory power fields. Control fields include HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable, and transmission-missed status/clear. Memory fields include DME memory power force/disable/state and default low-power state.

The DIG1 block defines frontend and backend display encoder fields, output CRC controls/results, test/random patterns, FIFO controls, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, HDMI double-buffer controls, TMDS control-character and DC-balancer fields, TMDS control generator fields, version, and force-disable. The DIG2 block begins the same pattern through HDMI generic packet control 0.

The DP1 block is the largest complete group in this chunk. It defines DisplayPort link status/configuration, pixel format, MSA/VBID fields, video stream enable/status, steering FIFO status/interrupts, video M/N timing, link framing, DPHY controls, 8b/10b, PRBS, scrambler, CRC, MST CRC, fast training, secondary-data-packet controls, audio M/N, MSE/MST slot allocation and status, MSO secondary stream controls, DSC mode, generic SDP controls for GSP0-GSP11, double-buffer status, metadata transmission, ALPM and AUX-less ALPM controls.

## Control Flow

There is no software control flow in this chunk. Runtime behavior is implied through generated constants used by C code that includes this header together with the matching offset header.

The typical consuming flow is:

1. Select the register offset macro from `dcn_3_1_4_offset.h`.
2. Use a matching `__SHIFT` and `_MASK` macro from this header to pack, clear, or extract a field.
3. Read, write, or read-modify-write the 32-bit MMIO register through AMD display register helper macros.
4. For repeated DIG/VPG/AFMT/DME instances, use the same programming sequence with the correct instance-numbered macro namespace, such as `DIG1_*` versus `DIG2_*`.

The register groups imply hardware sequencing even though this file does not implement it. Examples include setting generic packet payload bytes before asserting frame/immediate update bits, polling pending/taken bits for double-buffered updates, acknowledging FIFO or training status bits after reading status, and programming DP link/secondary-packet state in link-training or stream-enable flows.

## State And Side Effects

The macros themselves create no runtime state and perform no reads or writes. They are compile-time constants for 32-bit hardware register bit positions and masks.

When consumed by driver code, the fields represent hardware state in these areas:

- Generic packet and infoframe state for VPG/HDMI/DP, including payload bytes, line numbers, send/continuous modes, update locks, pending status, and missed-deadline status.
- Audio formatter state, including AFMT channel layout, IEC 60958 channel status, audio infoframe contents, CRC generation, ramp-test generation, FIFO overflow status, and memory power state.
- Display encoder state, including DIG frontend source selection, backend enable, TMDS encoding and control-character generation, FIFO calibration/error state, output CRC, test patterns, and HDMI deep-color/scrambling/error state.
- DP link state, including video stream enable/status, link framing, DPHY FEC/scrambler/training/CRC controls, MST/MSE allocation, secondary-data-packet enable and timing, DSC mode, metadata transmission, ALPM sleep/wakeup, and AUX-less ALPM timing.
- Double-buffered hardware update state in `*_DB_*`, `*_PENDING`, `*_TAKEN`, `*_TAKEN_CLR`, and `*_EN_DB_*` fields.

Many fields are packed into shared 32-bit registers. Consumers must preserve unrelated bits when only changing one field unless the hardware sequence requires a full register write. Several status and acknowledge-style fields likely have read-only or write-one-to-clear behavior, but access semantics are not encoded in this header.

## Dependencies

This header depends on the matching DCN 3.1.4 offset/address header for actual MMIO register addresses. The macros here supply only field positions and masks.

Runtime consumers are AMDGPU DC display code and generated register-table helpers that combine offsets, masks, and shifts through `REG_SET`, `REG_UPDATE`, `REG_GET`, `REG_SET_FIELD`, or similar access macros. The address-block comments place these constants in DIO/DIG/VPG/AFMT/DME/DP display-output programming paths, especially HDMI audio/infoframes, DP link training, secondary packet programming, MST/MSO slot allocation, ALPM, and metadata packet transmission.

The chunk also depends semantically on the hardware register database that generated it. Legal enumerated values, reset values, read/write permissions, polling requirements, and timing rules are outside this file.

## Risks And Invariants

- Boundary incompleteness: the chunk starts after the first `VPG1_VPG_GSP_FRAME_UPDATE_CTRL` shift and mask definitions and ends before the remaining `DIG2_HDMI_GENERIC_PACKET_CONTROL0` masks.
- Shift/mask pairs must stay aligned by exact register and field name. Mixing `DIG1_*` with `DIG2_*`, `VPG1_*` with `VPG2_*`, or `AFMT1_*` with `AFMT2_*` would compile only if a caller also changes names consistently, but would target a different hardware instance.
- Repeated patterns are intentional. VPG1/VPG2, AFMT1/AFMT2, DME1/DME2, and DIG1/DIG2 blocks mirror each other; DP1 has its own larger DP-specific surface. Mechanical edits should preserve instance numbering and repeated bit layouts unless checked against the register database.
- Generated-header errors are high impact. A wrong mask or shift can silently corrupt hardware programming for audio packets, HDMI infoframes, DP link training, MST slot allocation, ALPM, metadata packets, or encoder enable/disable flows.
- Status, pending, taken, clear, ack, missed, and error fields encode hardware handshakes. The header does not state which fields are read-only, write-one-to-clear, self-clearing, or require polling.
- Wide masks such as `0xFFFF0000L`, `0xFF000000L`, `0xFFF00000L`, and `0x80000000L` assume 32-bit register semantics. Consumers should avoid signedness or widening surprises when composing values.
- Some names preserve generator spelling, for example `CONFLICT_OCCURED`. These spellings are API identifiers and should not be normalized without updating all consumers.
- The empty `AFMT*_AFMT_INTERRUPT_STATUS` comments may be intentional placeholders for registers with no fields in this generated database; absence of macros should not be treated as a parse failure without checking adjacent ASIC headers.

## Unresolved Cross-Chunk References

- The previous chunk is required for the beginning of `VPG1_VPG_GSP_FRAME_UPDATE_CTRL`, including early shift definitions and the first frame-update masks.
- The next chunk is required for the rest of `DIG2_HDMI_GENERIC_PACKET_CONTROL0` and later DIG2 HDMI/DIG/TMDS/DP definitions.
- The companion `dcn_3_1_4_offset.h` header is required to map these fields to actual register offsets and base indexes.
- Driver call sites are required to determine which fields are actively programmed, which are diagnostic-only, and what ordering, delays, or polling loops are required.
- Hardware documentation or the generator source database is required for legal enum values, access permissions, reset values, reserved-bit handling, and write-one-to-clear semantics.
