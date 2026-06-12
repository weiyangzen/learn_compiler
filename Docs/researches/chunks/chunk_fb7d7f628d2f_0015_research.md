# Chunk Research: chunk_fb7d7f628d2f_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 31014-33232

## Scope

This chunk is a generated AMD DCN 3.5 register field header slice. It contains only preprocessor constants, all in the `#define <register>__<field>__SHIFT` and `#define <register>__<field>_MASK` style. These constants form a hardware register bitfield API for display driver code that needs to compose, update, or decode MMIO register values.

The range begins one line after the first field of `DP2_DP_MSO_CNTL`, so the `DP_MSO_NUM_OF_SSTLINK__SHIFT` definition is outside this chunk while the matching mask is inside it. The range ends inside `AFMT4_AFMT_AUDIO_INFO0`; only the shift fields and the checksum mask are visible, with the remaining masks continuing after line 33232.

The visible macro groups cover:

- `DP2_*` continuation: DisplayPort instance 2 MSO, DSC, secondary packet/GSP, double-buffering, MSA/VBID, ALPM, auxless ALPM, and GSP8-GSP11 controls.
- `VPG3_*`: video packet generator 3 generic packet access/data, GSP update controls, status, memory power, ISRC, and MPEG info fields.
- `AFMT3_*`: audio formatter 3 VBI/audio packet controls, audio infoframes, IEC 60958 channel status, CRC, ramp, status, source, and memory power fields.
- `DME3_*`: display micro-engine control and memory-control fields.
- `DIG3_*`: digital encoder 3 frontend/backend, HDMI, TMDS, FIFO, CRC, metadata, ACR, generic-packet, and test-pattern fields.
- `DP3_*`: DisplayPort instance 3 link, stream, DPHY, secondary packet, MST/MSE, MSO, DSC, ALPM, auxless ALPM, DB, MSA/VBID, and GSP controls.
- `VPG4_*`: video packet generator 4 fields mirroring the visible `VPG3_*` packet/status/power/ISRC/MPEG groups.
- `AFMT4_*` start: audio formatter 4 VBI control, audio packet control 2, and the beginning of audio infoframe 0.

## APIs And Data Structures

The API surface is the macro namespace itself. No C functions, structs, enums, or inline helpers are defined in this chunk. Each register field generally appears as a pair:

- `...__SHIFT` gives the bit offset to use when packing or extracting the field.
- `..._MASK` gives the already-positioned mask for isolating the field in a 32-bit register value.

The macros are partitioned by hardware block and instance number. `DP2_` and `DP3_` represent separate DisplayPort link instances with mostly parallel register layouts. `VPG3_`/`VPG4_`, `AFMT3_`/`AFMT4_`, `DME3_`, and `DIG3_` represent the companion packet/audio/encoder blocks for related display pipelines.

The most prominent field families are:

- DisplayPort secondary-data and generic stream packet controls: `DP*_DP_SEC_CNTL2` through `DP*_DP_SEC_CNTL7`, `DP*_DP_GSP8_CNTL` through `DP*_DP_GSP11_CNTL`, and `DP*_DP_GSP_EN_DB_STATUS`.
- DisplayPort transport/link programming: `DP3_DP_LINK_CNTL`, `DP3_DP_PIXEL_FORMAT`, `DP3_DP_CONFIG`, `DP3_DP_VID_STREAM_CNTL`, `DP3_DP_STEER_FIFO`, `DP3_DP_VID_TIMING`, `DP3_DP_LINK_FRAMING_CNTL`, DPHY training/CRC/scrambler/FEC-adjacent symbol controls, and MST/MSE slot allocation registers.
- DisplayPort low-power and update controls: `DP*_DP_ALPM_CNTL`, `DP*_DP_AUXLESS_ALPM_CNTL1` through `CNTL5`, and `DP*_DP_DB_CNTL`.
- HDMI/TMDS programming for DIG3: HDMI control/status/audio/ACR/VBI/infoframe/generic-packet registers, TMDS control-character and DC-balancer registers, and backend/AFMT bridge control.
- VPG generic packet state: indexed packet data access, per-generic-packet frame and immediate update request bits with corresponding pending bits, generic lock/conflict status, memory power controls, ISRC data bytes, and MPEG infoframe bytes.
- AFMT audio state: audio layout and channel selection, audio infoframe bytes, IEC 60958 channel-status bits, audio CRC control/result, ramp controls, packet enable/send settings, and audio source selection.

## Control Flow

There is no runtime control flow in the chunk. The preprocessor exposes constants that other driver code can use in register read/modify/write sequences. The implicit control-flow pattern for consumers is:

1. Select an instance-specific register macro from the companion address header or register table.
2. Use the matching `__SHIFT` and `_MASK` macros from this file to pack a field value or decode a field from a readback value.
3. Write the composed value to hardware, or poll/read status fields such as pending, active, conflict, lock, CRC, MST slot allocation, DB taken, and GSP send status bits.

The chunk itself cannot show those call sites, but the naming makes several hardware sequencing points visible. `*_SEND`, `*_SEND_PENDING`, `*_SEND_ACTIVE`, `*_SEND_IN_IDLE`, `*_FRAME_UPDATE`, `*_IMMEDIATE_UPDATE`, `*_PENDING`, `*_DB_PENDING`, `*_DB_TAKEN`, and `*_EN_DB_DISABLE` fields are meant to coordinate packet updates and double-buffered register latching. `*_DEADLINE_MISSED` fields expose failure status for scheduled secondary packets.

## State

The state represented here is hardware register state, not software-owned variables.

For `DP2`, this chunk continues from an earlier DP2 block and covers late DisplayPort packet/update state. It defines MSO stream enables for secondary packets, a DSC mode bit, GSP1-GSP7 send and line-number controls, GSP0-GSP11 double-buffer disable/status bits, DB latch status, MSA/VBID misc fields, metadata transmission controls, ALPM/auxless ALPM timing and wake fields, and GSP8-GSP11 packet fields.

For `DIG3` and `DP3`, the chunk contains a broad instance-3 pipeline surface. `DIG3` holds HDMI/TMDS encoder state, including generic packet enable/send/status bits, ACR N/CTS values and readback status, audio packet controls, FIFO watermarks, CRC/test-pattern controls, and TMDS serializer/control-character fields. `DP3` starts at basic link and stream controls, then proceeds through DPHY training/symbol/CRC controls, secondary audio/data packet controls, MST allocation tables and status, MSA timing, MSO/DSC, DB status, ALPM, auxless ALPM, and GSP8-GSP11 controls.

For `VPG3`/`VPG4`, the visible state is packet-generator data and update state. Both instances expose indexed generic-packet data bytes, per-packet frame/immediate update triggers and pending bits for generic packet slots 0-14, lock/conflict status, memory light-sleep controls, ISRC data access, and MPEG infoframe bytes.

For `AFMT3`/`AFMT4`, the visible state is HDMI/DP audio packet formatting. AFMT3 is complete in this chunk and includes VBI/audio packet controls, audio infoframe fields, 60958 channel-status fields, CRC/ramp/status controls, packet send controls, source control, and memory power bits. AFMT4 begins the same pattern but is cut off during `AFMT4_AFMT_AUDIO_INFO0`.

## Dependencies

The chunk depends on the surrounding generated header contract:

- Consumers must know the corresponding register addresses, usually from the matching `dcn_3_5_0_offset.h` or register-list headers. This chunk only defines field positions and masks, not register addresses.
- The macros assume 32-bit register fields; masks use `L`-suffixed hexadecimal constants such as `0x000000FFL` and `0xF0000000L`.
- Field names and instance prefixes must remain synchronized with AMD display driver register access tables and generated `reg_helper` style macros that expect `<register>__<field>__SHIFT` and `<register>__<field>_MASK` naming.
- The DisplayPort, HDMI, VPG, AFMT, DME, and DIG hardware blocks are coupled operationally even though this file has no explicit includes or type references in the visible range.

No local include directives, conditional compilation blocks, typedefs, or external declarations are visible in this slice.

## Risks

The main risk is data correctness. A wrong shift or mask silently targets the wrong hardware bitfield, which can cause broken link training, invalid infoframes, audio routing errors, incorrect MST slot allocation, failed low-power sequencing, or stale double-buffered packet state. Because these are generated constants, hand edits are especially risky and should be checked against the hardware register source.

Boundary completeness is another risk. The first visible register group is missing one shift definition from the previous line, and the final `AFMT4_AFMT_AUDIO_INFO0` group is incomplete. Any merged report or automated parser should avoid treating this chunk as a complete standalone description of those two registers.

Instance parallelism can hide copy/paste or generator defects. The `DP2` and `DP3` late packet-control groups, and the `VPG3`/`VPG4` and `AFMT3`/`AFMT4` groups, are structurally similar but not all fully visible here. Consumers should not infer unavailable instance definitions from visible sibling instances without checking adjacent chunks.

Several fields expose write-one-to-clear, pending, active, or hardware-updated status semantics by name, but this header does not encode access permissions. Code using these masks still needs the hardware programming guide or established driver sequences to know whether a bit is read-only, sticky, self-clearing, double-buffered, or safe to update while the stream is active.

## Unresolved Cross-Chunk References

- `DP2_DP_MSO_CNTL__DP_MSO_NUM_OF_SSTLINK__SHIFT` is at line 31013, just before this chunk, while its mask is visible at line 31021.
- Earlier DP2 register groups, including DP2 link/stream/DPHY/MST setup before `DP2_DP_MSO_CNTL`, are outside this chunk.
- `AFMT4_AFMT_AUDIO_INFO0` continues after line 33232 with the remaining masks for `CC`, `CT`, `CHECKSUM_OFFSET`, and `CXT`.
- The rest of `AFMT4` audio info, 60958, CRC, ramp, status, packet control, source, and memory-power groups are expected after this chunk based on the visible AFMT3 pattern but are not included in this line range.
- Register address definitions and higher-level driver code that consume these masks are outside this file slice.
