# Chunk Research: chunk_425e6a77185d_0013

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 26574-28795

## Scope

This chunk is a generated AMD DCN 3.5.0 ASIC register shift/mask header segment. It contains preprocessor constants only: each hardware bitfield normally appears as a `__SHIFT` macro and a matching `_MASK` macro, with no functions, structs, executable statements, or include logic. The visible range contains 2,219 `#define`s: 1,113 shift definitions and 1,106 mask definitions.

The chunk starts in the middle of the `VPG0_VPG_MPEG_INFO0` field set and ends in the middle of the `DIG1_HDMI_GENERIC_PACKET_CONTROL10` field set, so both boundaries depend on adjacent chunks for complete register coverage.

## APIs and Exposed Interface

The public interface is the macro namespace consumed by AMDGPU/DC display code through register access helpers. The definitions encode bit positions and masks for packed MMIO register fields. Callers typically combine a register address macro from a sibling offset header with these `_SHIFT` and `_MASK` names through generated helper tables or register read-modify-write macros.

Major macro families in this slice:

- `VPG0_*` MPEG infoframe fields for the tail of VPG0 MPEG metadata.
- `AFMT0_*` audio formatter fields for HDMI/DP audio packet layout, channel status, CRC, ramp test controls, status/acks, infoframe source/update, audio source selection, and AFMT memory power state.
- `DME0_*` metadata engine control and memory power fields.
- `DIG0_*` digital frontend/backend, HDMI packet, HDMI ACR, AFMT bridge, TMDS, CRC, FIFO, and generic packet control fields.
- `DP0_*` DisplayPort link, pixel format, stream timing, DPHY/FEC/training/test/CRC, secondary data packet, MST/MSE/MSO, DSC, metadata, ALPM, generic secondary packet, and AUX-less ALPM fields.
- `VPG1_*`, `AFMT1_*`, and `DME1_*`, mirroring the same video packet generator, audio formatter, and metadata-engine concepts for instance 1.
- `DIG1_*` digital and HDMI fields for instance 1 up to the start of `DIG1_HDMI_GENERIC_PACKET_CONTROL10`.

The naming convention carries semantic structure:

- Prefix before the first double underscore names the register, such as `DP0_DP_SEC_CNTL6`.
- Text after the double underscore names the bitfield, such as `DP_SEC_GSP7_SEND_PENDING`.
- `__SHIFT` gives the bit offset.
- `_MASK` gives the already shifted bit mask, usually with an `L` suffix.

## Control Flow

There is no runtime control flow in this chunk. Hardware control flow is implied by status/command field pairs:

- Send/continuous/pending/active/deadline-missed fields for HDMI generic packets and DP secondary data packets.
- Interrupt/ack/mask fields for HDMI errors, DP video stream disable, FIFO/TU overflow, DPHY CRC, and AUX-less ALPM wake events.
- Double-buffer and update fields such as VPG generic packet frame/immediate update controls, HDMI generic packet update lock disable, DP MSE SAT update, DP DB pending/taken/taken-clear, and metadata DB pending/taken/clear.
- Power-control fields such as `*_MEM_PWR_DIS`, `*_MEM_PWR_FORCE`, and `*_MEM_PWR_STATE`.

Consumers of this header drive behavior by writing these fields in the correct order around hardware state machines. This file only provides the constants needed to address those fields.

## State Modeled by the Macros

The register fields visible here model several DCN display-output state machines:

- Video packet generator state: generic packet access/data, GSP frame and immediate update controls, generic status, ISRC data, MPEG info bytes, and VPG memory power state. In this chunk VPG0 is only represented by the final MPEG fields, while VPG1 has broader coverage.
- Audio formatter state: HDMI audio/VBI packet controls, IEC 60958 channel status words, audio infoframe fields, audio CRC controls/results, ramp-test controls, FIFO overflow and audio enable status, channel swapping, layout override, stream ID, HBR override, source selection, and AFMT memory power state.
- Metadata engine state: requestor ID, stream type, engine enable, DB pending/taken/taken-clear/disable, transmission-missed flags, and DME memory power fields.
- DIG/HDMI state: frontend source selection, FIFO calibration/reset/error, output CRC, HDMI metadata packet generation, HDMI scrambling/deep color/control/status, ACR packet generation and N/CTS values, VBI/ACP/ISRC/null/GC packets, audio/MPEG infoframes, 15 HDMI generic packet slots, generic-packet line scheduling, immediate-send pending bits, HDMI DB handshake, TMDS pattern/control/DC-balancer fields, and DIG version.
- DisplayPort state: link training complete/status, pixel encoding/depth/PPC mode, lane count, stream enable/status/disable-defer, steer FIFO/TU overflow, MSA misc and timing parameters, M/N generation, link framing, DPHY FEC/scrambler/bypass/training/test symbols/PRBS/CRC/MST CRC/fast training, secondary-data packet controls, audio timestamp/N/M fields, MSE SAT and rate controls/status, MSO controls, DSC enable/control, DB handshake, metadata transmission, ALPM sleep/standby/wakeup sequencing, GSP8-GSP11 controls, GSP enable DB status, and AUX-less ALPM timing/interrupt fields.

## Dependencies

This header segment depends on the generated register-address companion headers and the AMD DC register-access macros that know how to combine register addresses, masks, and shifts. By itself it does not define addresses or perform access.

Likely direct consumers are DCN 3.5 display code under AMDGPU DRM, especially modules configuring:

- HDMI/DP stream setup and packet scheduling.
- Audio formatter programming.
- DisplayPort link training, MST/MSE/MSO, DSC, FEC, and ALPM.
- VPG and DME generic/metadata packet injection.
- Register field tables built from generated `*_MASK_SH_LIST_*` style macros in nearby DCN headers.

The instance suffixes (`0`, `1`) imply that higher-level code chooses the correct register block based on link/pipe/engine instance. Cross-instance consistency matters because many AFMT/DME/DIG fields are repeated with only the instance prefix changed.

## Risks and Gotchas

- The file is generated hardware ABI data. Manual edits can silently corrupt register programming even if the code still compiles.
- Shift/mask mismatches are especially dangerous because the compiler cannot validate that a `_MASK` corresponds to its `__SHIFT`.
- This chunk contains fields with write-one-to-clear or handshake semantics visible by name, such as `*_ACK`, `*_CLR`, `*_PENDING`, `*_TAKEN`, and `*_MISSED`. Callers must preserve hardware-required ordering and avoid broad writes that clear unrelated status bits.
- Several fields are status or result fields, for example CRC result/valid, FIFO error/calibrated, HDMI active/error status, DPHY FEC active/ready status, and ALPM current/wakeup state. Treating these as ordinary writable controls would be a logic bug in consumers.
- Repeated generic packet fields are dense and patterned (`HDMI_GENERIC0` through `HDMI_GENERIC14`, `DP_SEC_GSP*`). Off-by-one instance/slot mapping errors are easy when generating tables from these names.
- Boundary incompleteness is material: the first visible `VPG0_VPG_MPEG_INFO0` macros are only the MB1/MB2 masks, without the checksum/MB0 shifts and masks in the preceding lines; the final `DIG1_HDMI_GENERIC_PACKET_CONTROL10` register lacks its later shift definitions and all masks in this chunk.
- Macro names ending in `_MASK_MASK` are not duplicated typos in this context; they represent fields whose hardware name itself ends in `MASK`, followed by the generated mask suffix.

## Unresolved Cross-Chunk References

- Lines before 26574 complete `VPG0_VPG_MPEG_INFO0`, including checksum and MB0 fields, and contain earlier VPG0 generic/ISRC definitions needed for a full VPG0 report.
- Lines after 28795 complete `DIG1_HDMI_GENERIC_PACKET_CONTROL10` with GSP8-GSP14 pending shifts, the line mask, and all pending masks, then continue into additional DIG1/HDMI fields.
- Earlier/later chunks are needed to compare all instance families. This range includes full `DP0` coverage but no `DP1`, partial `DIG1`, and only the tail of `VPG0`.
- Address macros for these field names are outside this file or outside this chunk; validating register offsets and access ordering requires the corresponding `*_offset.h`/register-list headers and the DCN 3.5 implementation code that consumes them.
