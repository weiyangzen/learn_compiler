# Chunk Research: chunk_e02df4207671_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 37102-39499

## Scope

This chunk is a generated AMD DCN 3.0.2 register shift/mask header slice. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks for display I/O hardware registers. There are no functions, structs, enums, data objects, inline helpers, executable statements, or direct MMIO offsets in this range.

The requested range starts inside the `VPG2_VPG_GSP_FRAME_UPDATE_CTRL` mask list. Lines before this chunk contain the register comment, all frame-update shifts, all frame-update masks, and the pending masks for generic packet slots 0 through 10. The first visible lines are only the pending masks for slots 11 through 14. The range ends inside `DIG3_HDMI_GENERIC_PACKET_CONTROL5`: it includes all immediate-send and pending shifts for generic packet slots 0 through 14, and masks only through `HDMI_GENERIC5_IMMEDIATE_SEND_MASK`; the remaining masks continue after the chunk.

Within those boundaries, the chunk contains 2,171 `#define` entries: 1,093 shift macros and 1,078 mask macros. The imbalance is explained by the partial register groups at both ends.

## APIs And Register Contracts

The exported API is the macro namespace consumed by AMDGPU/DC register access code:

- `...__SHIFT` macros define the least-significant bit position for a hardware field.
- `..._MASK` macros define the field mask in the 32-bit register value, using `L`-suffixed constants.
- Prefixes encode hardware instance and block, for example `VPG2_`, `AFMT2_`, `DME2_`, `DIG2_`, `DP2_`, `VPG3_`, `AFMT3_`, `DME3_`, and `DIG3_`.

The visible `VPG2` tail covers generic-packet GSP immediate update controls, generic status, memory power, ISRC packet data access/data bytes, and MPEG info bytes. The chunk begins with the last pending masks from the preceding `VPG2_VPG_GSP_FRAME_UPDATE_CTRL` register.

The `AFMT2` address block (`dce_dc_dio_dig2_afmt_afmt_dispdec`) covers HDMI/DP audio formatter fields: VBI packet audio scheduling, audio layout/channel enable/DP stream ID overrides, audio infoframe payload bytes, IEC 60958 channel-status fields, audio CRC controls/results, ramp generator controls, formatter status, audio packet controls, infoframe controls, audio source selection, and AFMT memory power gating.

The `DME2` block defines dynamic metadata control and memory-control fields, including DME enable, mode, transmission line, repeat behavior, version, and light/deep sleep or shutdown controls.

The `DIG2` block covers display encoder frontend/backend, HDMI, TMDS, AFMT bridge, lane-enable, and force-disable fields. Notable families include DIG frontend control, output CRC, clock/test/random pattern generation, FIFO status, HDMI metadata packet control, HDMI control/status, audio and ACR packet controls, VBI/infoframe controls, generic HDMI packet slot controls 0 through 14, generic packet line controls, double-buffer control/status, ACR N/CTS status values, TMDS control and DC-balance fields, digital backend enable/control, lane enable, and force-disable.

The `DP2` address block (`dce_dc_dio_dp2_dispdec`) covers DisplayPort link and stream field macros: link count/rate, pixel format, MSA colorimetry/misc/timing/VBID fields, stream timing and M/N values, link framing, DPHY training/symbol/8b10b/PRBS/scrambler/CRC/fast-training controls, secondary-data packet controls and framing, audio M/N and timestamp fields, MST/MSE slot allocation/update/status fields, MSO control, DSC controls, metadata transmission, bytes-per-pixel, ALPM, GSP8-GSP11 controls, and GSP enable double-buffer status.

The `VPG3`, `AFMT3`, and `DME3` blocks repeat the same register contracts for the DIG3 pipeline instance: VPG generic packet access/data/update/status/ISRC/MPEG fields, AFMT audio/infoframe/channel-status/CRC/ramp/status/source/memory fields, and DME metadata/memory fields.

The visible `DIG3` block begins the third display encoder instance. It covers frontend control, output CRC, clock/test/random pattern generation, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe fields, generic HDMI packet control for slots 0 through 14, and the start of immediate generic packet sending through `DIG3_HDMI_GENERIC_PACKET_CONTROL5`.

## Control Flow

There is no runtime control flow in this chunk. The effective ordering is generator and hardware-block ordering:

1. Finish a partial `VPG2` GSP frame-update mask group from the previous chunk.
2. Complete the remaining `VPG2` packet/update/status/power/ISRC/MPEG field groups.
3. Define the `AFMT2`, `DME2`, `DIG2`, and `DP2` register field groups.
4. Define the `VPG3`, `AFMT3`, `DME3`, and partial `DIG3` register field groups.
5. Stop partway through `DIG3_HDMI_GENERIC_PACKET_CONTROL5`.

Runtime sequencing is entirely external. Driver code that includes this header decides when to compose field values, perform MMIO reads or writes, poll status bits, clear sticky status, or acknowledge hardware events.

## State And Data Effects

This chunk allocates no storage and mutates no C state. The represented state lives in hardware registers when downstream code uses these constants with register offsets and access helpers.

Important hardware state categories represented here include:

- VPG packet state: generic packet access index, packet data bytes, per-slot frame/immediate update requests, pending bits, conflict/lock status, memory power state, ISRC data bytes, and MPEG info bytes.
- AFMT audio state: HDMI audio packet scheduling, layout and channel enablement, DP audio stream ID, HBR/60958 overrides, audio infoframe fields, IEC 60958 channel-status fields, CRC state/results, ramp generator settings, source selection, and memory power gating.
- DME metadata state: enablement, mode, repeat scheduling, line selection, version control, and memory power state for dynamic metadata handling.
- DIG/HDMI state: output CRC/test-pattern configuration, FIFO overflow/underflow status, HDMI packing/scrambling/deep-color/error flags, audio/ACR/VBI/infoframe controls, generic packet send/continue/line-reference/update-lock controls, immediate packet-send pending state, double-buffer lock/taken/disable status, ACR N/CTS values, and AVMUTE/general-control fields.
- TMDS state: TMDS control characters, sync character patterns, generated control bits, DC-balancer control, DC-balance characters, stereosync selection, and data-enable/DC-balance generator settings.
- DP state: link and stream format, MSA fields, DPHY training/test/CRC/scrambler controls, fast-training completion/acknowledge state, secondary-data packet enablement and collision/deadline status, audio M/N/timestamp fields, MST/MSE slot allocation, MSO controls, DSC controls, metadata transmission, ALPM controls, and DP generic secondary packet controls.

Some fields are command or handshake bits rather than passive configuration. Examples include `*_PENDING`, `*_CLR`, `*_ACK`, `*_TAKEN`, `*_UPDATE`, `*_DONE`, and collision/status fields. Correct behavior depends on the access semantics supplied by hardware documentation and external driver code.

## Dependencies

- This chunk depends on file-level include guards and generated-header context defined earlier in `dcn_3_0_2_sh_mask.h`.
- These macros must be paired with companion DCN 3.0.2 register offset/base-index definitions, especially the corresponding offset header, because this file provides bit positions and masks but not MMIO addresses.
- Consumers depend on AMD display register helper conventions that combine offset macros, shift macros, and mask macros for extraction, insertion, and read-modify-write operations.
- The preprocessor does not enforce pairing. A `DIG3_*` mask can compile if accidentally used with a `DIG2_*` or unrelated register offset, so correctness relies on generated tables and driver discipline.
- Hardware reset values, read/write permissions, write-one-to-clear behavior, sticky status behavior, reserved bits, and ordering constraints are not encoded in this header.

## Risks And Edge Cases

- Boundary risk: the chunk is not self-contained. It starts after most of `VPG2_VPG_GSP_FRAME_UPDATE_CTRL` and ends before completing `DIG3_HDMI_GENERIC_PACKET_CONTROL5`.
- Generated metadata drift is high impact. A wrong shift or mask compiles cleanly but can program the wrong display hardware bits, causing HDMI/DP link failures, bad packet contents, audio issues, broken metadata delivery, or incorrect status polling.
- Repeated instance blocks are visually similar. `DIG2`/`DIG3`, `VPG2`/`VPG3`, `AFMT2`/`AFMT3`, and slot-indexed generic-packet fields are easy to confuse in manual edits or reviews.
- The `L` suffix on masks such as high-bit fields can interact poorly with signed `long` assumptions on some build targets or ad hoc tooling. Existing driver helpers should keep values in register-width unsigned types.
- Handshake fields such as pending, clear, acknowledge, taken, collision, and update bits may have side effects on write. Treating them as ordinary configuration fields can drop events, leave pending state uncleared, or acknowledge hardware unexpectedly.
- The header supplies no field-width validation. Callers can encode out-of-range values unless helper macros or higher-level code masks and shifts correctly.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `VPG2_VPG_GSP_FRAME_UPDATE_CTRL`, including its register comment, shift macros, frame-update masks, and pending masks for slots 0 through 10.
- The following chunk contains the remainder of `DIG3_HDMI_GENERIC_PACKET_CONTROL5` masks starting after `HDMI_GENERIC5_IMMEDIATE_SEND_MASK`, then likely continues the rest of the `DIG3` HDMI generic packet, GC, ACR, AFMT, TMDS, backend, lane, and force-disable field groups.
- Register offsets, base indices, and address-block base definitions are outside this chunk, so this report cannot verify that each visible mask/shift pair is paired with the correct MMIO address macro.
- Runtime users are outside this header. This chunk alone cannot determine which generated fields are actively used by DCN 3.0.2 driver paths and which are present only for register-spec completeness.
- Whole-file synthesis should reconcile the repeated `DIG2` and `DIG3` plus `VPG`/`AFMT`/`DME` instance layouts with adjacent chunks to confirm whether any apparent differences are intentional or only artifacts of line-range boundaries.
