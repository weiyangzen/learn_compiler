# Chunk Research: chunk_679e17cdf391_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 31002-33220

## Scope

This chunk is a generated AMD DCN 3.5.1 ASIC register shift/mask header slice. It contains only preprocessor constants in the generated register-field style:

- `#define <register>__<field>__SHIFT <bit_offset>`
- `#define <register>__<field>_MASK <positioned_mask>`

There are no functions, structs, enums, includes, conditionals, or executable statements in this line range. The chunk provides a hardware register bitfield API for display driver code that composes, updates, or decodes MMIO register values for DisplayPort, HDMI/TMDS, VPG, AFMT, DME, and DIG display blocks.

The range begins in the middle of `DP2_DP_MSO_CNTL`: lines 31002-31007 contain only the later masks for secondary ASP/ATP/AIP/ACM/GSP0/GSP1 enable fields, while the matching shifts and two earlier masks are just before this chunk. The range ends in the middle of `AFMT4_AFMT_AUDIO_INFO1`: line 33220 contains the `AFMT_AUDIO_INFO_CA` mask, while the remaining masks for that register continue after the chunk.

Major visible macro groups are:

- `DP2_*` continuation: DisplayPort instance 2 MSO, DSC, secondary packet/GSP, double-buffering, MSA/VBID, metadata transmission, ALPM, auxless ALPM, and GSP8-GSP11 controls.
- `VPG3_*`: video packet generator instance 3 generic packet access/data, frame/immediate update controls, status, memory power, ISRC, and MPEG info fields.
- `AFMT3_*`: audio formatter instance 3 VBI packet control, audio packet control, audio infoframes, IEC 60958 channel status, CRC, ramp, status, source, and memory power fields.
- `DME3_*`: display micro-engine control and memory-control fields.
- `DIG3_*`: digital encoder instance 3 frontend/backend, FIFO, CRC, test pattern, HDMI, ACR, generic packet, DB, and TMDS fields.
- `DP3_*`: DisplayPort instance 3 link, pixel format, stream, DPHY, secondary data packet, MST/MSE, MSO, DSC, DB, ALPM, auxless ALPM, and GSP controls.
- `VPG4_*`: video packet generator instance 4 fields mirroring the visible `VPG3_*` packet/status/power/ISRC/MPEG groups.
- `AFMT4_*` start: audio formatter instance 4 VBI packet control, audio packet control 2, full `AUDIO_INFO0`, and the beginning of `AUDIO_INFO1`.

## APIs And Data Structures

The API surface is the macro namespace itself. Consumers combine these field constants with register addresses from companion offset/register headers and with driver register helper macros. A typical consumer uses a mask to clear or isolate a field and a shift to pack or unpack the raw value.

The visible register-field API is instance-qualified. `DP2_` and `DP3_` identify separate DisplayPort instances. `VPG3_`/`VPG4_` and `AFMT3_`/`AFMT4_` identify corresponding video packet generator and audio formatter instances. `DIG3_` and `DME3_` cover the digital encoder and display micro-engine for instance 3.

Important visible field families include:

- DisplayPort secondary packet and generic stream packet control: `DP*_DP_SEC_CNTL2` through `DP*_DP_SEC_CNTL7`, `DP*_DP_GSP8_CNTL` through `DP*_DP_GSP11_CNTL`, and `DP*_DP_GSP_EN_DB_STATUS`.
- DisplayPort multi-stream and timing state: `DP*_DP_MSO_CNTL`, `DP*_DP_MSO_CNTL1`, `DP*_DP_MSA_TIMING_PARAM1` through `PARAM4`, `DP*_DP_MSA_VBID_MISC`, and `DP*_DP_DSC_CNTL`.
- DisplayPort low-power and update state: `DP*_DP_ALPM_CNTL`, `DP*_DP_AUXLESS_ALPM_CNTL1` through `CNTL5`, and `DP*_DP_DB_CNTL`.
- DisplayPort instance 3 link/PHY programming: `DP3_DP_LINK_CNTL`, `DP3_DP_PIXEL_FORMAT`, `DP3_DP_CONFIG`, `DP3_DP_VID_STREAM_CNTL`, `DP3_DP_STEER_FIFO`, `DP3_DP_DPHY_*`, `DP3_DP_LINK_FRAMING_CNTL`, and DPHY CRC/training/scrambler controls.
- DisplayPort instance 3 secondary audio and MST/MSE programming: `DP3_DP_SEC_CNTL`, `DP3_DP_SEC_CNTL1`, `DP3_DP_SEC_FRAMING*`, `DP3_DP_SEC_AUD_*`, `DP3_DP_MSE_RATE_*`, `DP3_DP_MSE_SAT*`, and status variants.
- HDMI/TMDS programming for `DIG3`: HDMI control/status/audio/ACR/VBI/infoframe/generic packet registers, generic packet control groups 0-10, HDMI DB control, ACR values/status, TMDS character/control/DC-balancer fields, and DIG frontend/backend controls.
- VPG generic packet state: indexed generic-packet data bytes, frame update and immediate update trigger bits for generic packet slots 0-14, pending bits, generic lock/conflict status, memory light-sleep controls, ISRC bytes, and MPEG infoframe bytes.
- AFMT audio state: audio layout/channel controls, VBI packet controls, audio infoframe bytes, IEC 60958 channel status fields, CRC control/result, ramp controls, audio packet control, audio source selection, status, and memory power fields.

## Control Flow

There is no direct runtime control flow in this chunk. All control behavior is implicit in how other driver code uses the generated constants in register read/modify/write sequences.

The common consumer flow is:

1. Select a hardware register address from a companion generated offset/register definition.
2. Use this header's `__SHIFT` and `_MASK` pair for the relevant field.
3. Compose a 32-bit register value, update the hardware register, or decode a readback/status value.
4. For pending/status fields, poll or test the masked bit until hardware reports the expected state.

Several field names reveal sequencing roles even though no code is present here:

- `*_SEND`, `*_SEND_PENDING`, `*_SEND_ACTIVE`, `*_SEND_IN_IDLE`, and `*_SEND_DEADLINE_MISSED` are used around scheduled DisplayPort secondary packets and generic stream packets.
- `*_FRAME_UPDATE`, `*_IMMEDIATE_UPDATE`, and matching `*_PENDING` fields describe VPG packet update requests and hardware completion state.
- `*_DB_PENDING`, `*_DB_TAKEN`, `*_DB_TAKEN_CLR`, `*_DB_LOCK`, `*_DB_DISABLE`, and `*_EN_DB_DISABLE` describe double-buffered register update sequencing.
- `*_CONFLICT_OCCURED` and `*_CONFLICT_CLR` expose VPG generic packet locking/conflict status and clearing.
- DPHY training, CRC, scrambler, FIFO, ACR, and MST slot-allocation fields imply programming sequences owned by higher-level display link and encoder code.

## State

The state represented here is hardware register state, not software-owned state.

For `DP2`, the chunk continues late DisplayPort instance 2 definitions. It includes MSO secondary packet enables, DSC mode, GSP1-GSP7 send controls, GSP line-number registers, GSP0-GSP11 double-buffer disable/status bits, send-active/send-in-idle status, DP DB/VUPDATE DB bits, MSA VBID misc fields, metadata transmission controls, ALPM control fields, auxless ALPM timing/wake fields, and GSP8-GSP11 packet payload/control fields.

For `VPG3`, the visible state covers generic packet data access and update latching. It exposes a packet data index, four data bytes, frame update and immediate update request/pending bits for generic packet slots 0-14, lock/conflict status, memory power/light-sleep controls, ISRC data indexing/bytes, and MPEG infoframe bytes/update state.

For `AFMT3`, the chunk contains a mostly complete audio formatter register surface. It defines VBI packet control fields, audio layout/channel/stream controls, audio infoframe fields, IEC 60958 channel-status fields, audio CRC setup/result fields, ramp controls, status bits, audio packet enable/send controls, audio source selection, and AFMT memory power state.

For `DME3` and `DIG3`, the chunk covers encoder-oriented state. `DME3` exposes DME mode, stream/source selection, serializer swap, OE, clock selection, timing sync, ready status, and memory power controls. `DIG3` covers frontend clock/source/stereo CRC fields, output CRC, clock/test/random pattern controls, FIFO controls, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic-packet/DB fields, ACR generated values and readback status, AFMT bridge control, backend enable/symclk/timing controls, TMDS controls, TMDS control character and feedback fields, TMDS DC balancer controls, and version fields.

For `DP3`, this chunk starts at the top of the DisplayPort instance 3 field namespace and continues through late packet and low-power controls. It includes link enable/rate fields, pixel format and MSA colorimetry, stream control, steering FIFO configuration, MSA misc/timing fields, DPHY internal/training/symbol/8b10b/PRBS/scrambler/CRC/fast-training controls, secondary data/audio controls, packet framing, timestamp and packet control, MSE rate and slot-allocation tables/status, MSO and DSC controls, DB/VUPDATE DB state, metadata transmission, ALPM, GSP8-GSP11 controls, GSP double-buffer status, and auxless ALPM controls.

For `VPG4`, the visible state mirrors the `VPG3` packet generator pattern: generic packet data indexing/bytes, frame and immediate update request/pending bits for slots 0-14, status/conflict bits, memory light-sleep fields, ISRC data indexing/bytes, and MPEG infoframe fields.

For `AFMT4`, the chunk starts the audio formatter instance 4 pattern. It includes VBI packet control, `AFMT_AUDIO_PACKET_CONTROL2`, full `AFMT_AUDIO_INFO0` field definitions, and the first five `AFMT_AUDIO_INFO1` definitions through the `CA` mask.

## Dependencies

This chunk depends on the broader generated AMD display register-header contract:

- Register addresses are not defined here. Consumers need companion offset/register headers for DCN 3.5.1, typically the generated files adjacent to this mask header.
- The naming convention must remain synchronized with AMD display driver register helpers that expect `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- The constants assume 32-bit hardware register values. Masks are positioned hexadecimal constants with an `L` suffix.
- DisplayPort, HDMI, VPG, AFMT, DME, and DIG hardware blocks are operationally coupled by higher-level driver code, even though this slice has no explicit type or include dependency.
- Access semantics are not encoded in these macros. Read-only, write-one-to-clear, self-clearing, sticky, pending, active, and double-buffered behavior must be known from hardware documentation or existing driver sequences.

## Risks

The primary risk is register data correctness. A wrong shift or mask can silently alter the wrong hardware bits, causing broken link training, bad MST slot allocation, malformed DisplayPort secondary packets, stale generic packet updates, incorrect HDMI infoframes, audio routing errors, CRC/test-pattern confusion, low-power sequencing bugs, or stream enable failures.

Boundary incompleteness is important for this chunk. `DP2_DP_MSO_CNTL` is already in progress at line 31002, so this chunk cannot describe that register completely without the preceding lines. `AFMT4_AFMT_AUDIO_INFO1` is incomplete at line 33220, so this chunk cannot describe that register completely without the following lines.

Generated instance parallelism can hide subtle mistakes. Many `DP2`/`DP3`, `VPG3`/`VPG4`, and `AFMT3`/`AFMT4` groups are structurally similar, but consumers should not infer fields by analogy when a definition is outside the visible line range. Each instance-specific macro must be checked directly.

Several fields appear to be status, pending, clear, or hardware-controlled bits by name. Misusing these as ordinary read/write fields could clear sticky state, wait on the wrong condition, or write a value that hardware ignores or self-clears. The header does not distinguish these access modes.

## Unresolved Cross-Chunk References

- `DP2_DP_MSO_CNTL` begins before this chunk. Lines 30994-31001 contain the visible shifts and earlier masks for `DP_MSO_SEC_ASP_ENABLE`, `DP_MSO_SEC_ATP_ENABLE`, `DP_MSO_SEC_AIP_ENABLE`, `DP_MSO_SEC_ACM_ENABLE`, `DP_MSO_SEC_GSP0_ENABLE`, `DP_MSO_SEC_GSP1_ENABLE`, `DP_MSO_NUM_OF_SSTLINK_MASK`, and `DP_MSO_SEC_STREAM_ENABLE_MASK`.
- Earlier `DP2` link, stream, DPHY, MST/MSE, and initial MSO fields are outside this line range.
- `AFMT4_AFMT_AUDIO_INFO1` continues after line 33220 with `AFMT_AUDIO_INFO_LSV_MASK`, `AFMT_AUDIO_INFO_DM_INH_MASK`, and `AFMT_AUDIO_INFO_LFEPBL_MASK`.
- `AFMT4_AFMT_60958_0` and the rest of the AFMT4 60958, CRC, ramp, status, packet-control, source-control, and memory-power groups begin after this chunk.
- The register address definitions and the driver call sites that use these masks are outside this chunk and must be consulted to connect these constants to actual MMIO operations.
