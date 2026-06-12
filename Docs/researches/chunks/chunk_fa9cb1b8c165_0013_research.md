# Chunk Research: chunk_fa9cb1b8c165_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`  
Line range: 26562-28783

## Scope

This chunk is a generated AMD DCN 3.5.1 ASIC register field mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for MMIO register fields. There are no functions, structs, calls, branches, loops, locks, or direct register accesses in this line range.

The range starts at the final visible mask for `VPG0_VPG_MPEG_INFO1`, then covers AFMT/DME/DIG/HDMI and DisplayPort instance 0 fields, VPG/AFMT/DME/DIG/HDMI instance 1 fields, and ends inside `DIG1_HDMI_GENERIC_PACKET_CONTROL10` before that register's full mask list is visible.

## Exported APIs and Macro Families

- The file-level API is the macro namespace itself. Each register field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; when the hardware field name already contains `MASK`, generated names can contain `MASK_MASK`, such as error-mask style fields in HDMI and DP status/control registers.
- `VPG0` is represented only by the tail mask `VPG_MPEG_INFO_UPDATE_MASK` for `VPG0_VPG_MPEG_INFO1`; the rest of the VPG0 MPEG info register is outside this chunk.
- `AFMT0_*` and `AFMT1_*` expose audio formatter fields for VBI/audio packet control, HDMI audio packet limits, audio layout/channel enable/DP stream ID/HBR override, audio infoframe payload fields, IEC 60958 channel status words, audio CRC control/result, audio test ramp counters, status and FIFO overflow/change ack bits, audio source select, infoframe update/source, and AFMT memory power force/disable/state.
- `DME0_*` and `DME1_*` define metadata engine control and memory-power fields. The visible fields include metadata HUBP requestor ID, engine enable, stream type, double-buffer pending/taken status and clear/disable controls, transmission-missed status/clear, memory power force/disable/state, and default low-power memory state.
- `DIG0_*` and `DIG1_*` define front-end and HDMI transmitter fields. Common visible groups include DIG source/stereo/bypass selection, output CRC control/result, clock and test-pattern generation, random-pattern seed, FIFO enable/reset/level/calibration/error state, HDMI metadata packet scheduling, HDMI control/status, audio delay, ACR packet controls, VBI and infoframe sends/line numbers, generic packet send/continuous/line-reference/update-lock controls, generic packet immediate-send pending bits, AVMUTE/general-control fields, generic packet line-number registers, HDMI double-buffer control for generic packets, ACR N/CTS values and readback status, AFMT mode select, backend clock/control, TMDS control characters and generator counters, DCBalancer control, and DIG version.
- `DP0_*` is the largest family in this chunk. It covers DP link enable/link-rate/lane-count and enhanced framing, pixel encoding/component depth, MSA colorimetry and timing parameters, stream enable, steering FIFO, DPHY internal/control/training/symbol/8b10b/scrambler/PRBS/CRC/fast-training fields, VBID and video interrupts, secondary-data-packet controls and framing, audio N/M programming and readback, MST/MSE rate and slot allocation tables plus status, MSO controls, DSC mode, metadata transmission, ALPM and AUX-less ALPM controls, GSP8-GSP11 packet controls, GSP double-buffer status, DP DB control, and MSA VBID misc fields.
- `VPG1_*` covers generic packet access/data, GSP frame-update controls, immediate-update controls, generic status, memory power, ISRC access/data, and MPEG info fields. The packet-control macros expose packet stream selection, frame update pending/lock behavior, line scheduling, line references, immediate update triggers and pending state, generic packet sent indicators, and memory power state.
- The final visible `DIG1_HDMI_GENERIC_PACKET_CONTROL10` section includes the shift for generic packet 14 line number, shifts for generic packet 0-14 enable double-buffer pending bits, the mask for generic packet 14 line, and only the first pending mask for generic packet 0.

## Control Flow and Programming Model

This chunk has no executable control flow. The programming model is implied by field names and repeated hardware block layouts:

- Driver code elsewhere combines companion register offsets with these masks and shifts in MMIO read/modify/write helpers.
- HDMI and VPG generic packet programming appears staged: software writes packet data or line controls, selects send/continuous/immediate behavior, observes pending/sent/status fields, and may use update-lock or double-buffer-pending fields to coordinate changes with frame boundaries.
- AFMT audio setup likely follows source/layout/channel programming, IEC 60958/audio infoframe payload programming, optional CRC/test ramp controls, packet-send enable, and status/ack handling for FIFO overflow or audio enable changes.
- DME metadata programming uses requestor/source selection, engine enable, double-buffer pending/taken observation, clear bits, missed-transmission status, and memory power controls.
- DIG/HDMI setup sequences configure source routing, FIFO reset/calibration, HDMI timing/control, ACR/audio/VBI/infoframe/generic packet behavior, error status/ack/masks, and TMDS/backend controls.
- DP0 programming spans link setup, DPHY training/test/CRC/scrambler/PRBS controls, stream/MSA timing, secondary packet scheduling, MST/MSE slot allocation, DSC/MSO/ALPM controls, metadata transmission, and pending/status polling.

## State Represented

The macros describe hardware register bit layout, not software-owned state. Visible hardware state categories include:

- Audio formatter state: HDMI/DP audio packet configuration, channel/layout status, channel status words, infoframe contents, CRC capture result, test-ramp counters, FIFO overflow, HBR/audio enable status, source select, and memory power state.
- Metadata engine state: metadata requestor routing, enable/disable state, double-buffer pending/taken state, missed-transmission status, and memory power state.
- DIG/HDMI state: source selection, stereo/bypass paths, FIFO reset/read levels/calibration/error status, output CRC, test-pattern generation, HDMI packet scheduling, ACR and audio packet behavior, metadata/infoframe/VBI/generic packet state, AVMUTE/general-control state, TMDS controls, backend clock state, and HDMI error/status bits.
- DP0 state: link and lane configuration, pixel format and MSA timing, stream enable, DPHY training/test/CRC/scrambler/fast-training status, secondary packet and audio timing, MST/MSE slot allocation and update status, MSO/DSC mode, ALPM and AUX-less ALPM parameters, GSP packet scheduling, metadata transmission, and double-buffer status.
- VPG1 state: generic packet memory/data access, frame-update and immediate-update packet scheduling, sent indicators, ISRC/MPEG packet data fields, and VPG memory power state.

## Dependencies and Consumers

This slice depends only on C preprocessor inclusion and the generated AMD register-header naming convention. It must be paired with companion DCN 3.5.1 register offset/base-index headers to bind these masks and shifts to actual MMIO addresses.

Expected consumers are AMDGPU Display Core register tables and block-specific driver code for audio formatting, metadata, DIG/HDMI, DP link/stream management, VPG packets, and power/status handling. This header does not define legal enum values, reset defaults, units, timing constraints, clear/ack semantics, clock and power prerequisites, or ordering requirements.

## Risks

- The line range starts mid-register: only `VPG0_VPG_MPEG_INFO1__VPG_MPEG_INFO_UPDATE_MASK` is visible, with the matching shifts and earlier masks outside this chunk.
- The line range ends mid-register: `DIG1_HDMI_GENERIC_PACKET_CONTROL10` is incomplete, with most generic packet enable double-buffer pending masks expected after line 28783.
- These constants directly describe MMIO bit placement. Any wrong shift or mask can corrupt adjacent fields in the same register and cause audio, HDMI packet, DP link, metadata, FIFO, or power-state failures.
- Several fields are status, interrupt, ack, clear, pending, or mask bits adjacent to normal configuration bits. Callers must preserve unrelated bits and follow hardware-specific write-one-to-clear or clear-on-write behavior that is not documented here.
- Repeated instance families invite generated-table drift. `AFMT0/1`, `DME0/1`, and `DIG0/1` look structurally mirrored in this chunk, but a consumer should compare adjacent chunks or generated sources before assuming all instances and suffixes are identical.
- Multi-bit selectors expose only width and position. Valid values for source selects, packet modes, line references, DP link rates, DPHY training patterns, MST slot sources, DSC/MSO modes, ALPM controls, and metadata stream types must come from hardware documentation or other driver code.
- High-bit masks such as `0x80000000L`, full-width masks, and fields named `*_MASK_MASK` require unsigned-style MMIO handling and careful generated-name use to avoid confusing hardware "mask" fields with C bit masks.

## Unresolved Cross-Chunk References

- Lines before 26562 contain the full `VPG0_VPG_MPEG_INFO1` shift/mask group and earlier VPG0 packet state needed to understand the visible tail mask.
- Lines after 28783 continue `DIG1_HDMI_GENERIC_PACKET_CONTROL10`, likely completing the remaining generic packet enable double-buffer pending masks and then the rest of the DIG1/DP1/VPG-related sequence.
- Companion generated DCN 3.5.1 offset and base-index headers are required to map these field definitions to register addresses.
- Driver source outside this header is required to resolve enum values, update sequencing, audio/packet scheduling rules, DP training/link-management flows, power-domain requirements, and status clear/ack semantics.
