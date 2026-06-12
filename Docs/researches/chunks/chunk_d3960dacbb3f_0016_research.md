# Chunk Research: chunk_d3960dacbb3f_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`, lines 36995-39388.

## Scope

This chunk is part of a generated AMD DCN 3.1.4 ASIC register shift/mask header. It contains preprocessor `#define` constants only: register field `__SHIFT` values and corresponding bit `MASK` values. There are no functions, structs, enums, inline helpers, or executable control-flow constructs in this line range.

The chunk begins in the middle of the `DP_AUX3_AUX_DPHY_TX_CONTROL` register definition, continues through complete address blocks for AUX4, DIG0 VPG, DIG0 AFMT, DME0, DIG0, and DP0, and ends in the middle of `VPG1_VPG_GSP_FRAME_UPDATE_CTRL`.

## API Surface

The exposed API is the macro namespace consumed by AMDGPU Display Core register access code. Each macro name follows the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in the 32-bit MMIO register value.

Major register families covered:

- `DP_AUX3_*` tail fields: AUX DPHY RX timing/status, AUX GTC sync control/status/error fields, and PHY wake control.
- `DP_AUX4_*`: complete DisplayPort AUX channel 4 control surface, including AUX enable/reset, software transaction control/status/data, link service status/data, arbitration, interrupts, DPHY TX/RX timing and status, GTC sync controls/status, and PHY wake handshake fields.
- `VPG0_*`: DIG0 video packet generator generic packet data, frame/immediate update triggers and pending bits, generic status, memory power controls, ISRC data access, and MPEG infoframe fields.
- `AFMT0_*`: audio formatter fields for VBI/audio packet control, audio infoframes, IEC 60958 channel status, audio CRC, ramp/test audio controls, audio status/acks, source select, and memory power controls.
- `DME0_*`: metadata engine control and memory power controls, including requestor ID, enable, stream type, double-buffer pending/taken/clear, transmission-missed status, and low-power state.
- `DIG0_*`: digital front-end/back-end controls, output CRC, test/random patterns, FIFO controls, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, HDMI double-buffering, TMDS pattern/control fields, audio formatter clock control, DIG version, and force-disable.
- `DP0_*`: DisplayPort link, stream, main stream attribute, DPHY, training, CRC, secondary data packet/audio, MST/MSE, MSO, DSC, metadata, ALPM, generic secondary packet slots 8-11, GSP enable double-buffer status, and AUX-less ALPM controls.
- `VPG1_*` head fields: VPG1 generic packet access/data and the beginning of frame update control fields.

## Control Flow

There is no runtime control flow in this chunk. The implied control flow exists in register programming sequences outside this header:

- Consumers write field values by applying a `*_MASK` and shifting by `*_SHIFT`.
- Consumers poll status fields such as `*_DONE`, `*_PENDING`, `*_ACTIVE`, `*_RESET_DONE`, `*_LOCK_*`, `*_DB_TAKEN`, `*_INT`, or `*_STATUS`.
- Consumers acknowledge or clear state through fields ending in `*_ACK`, `*_CLR`, or `*_CLEAR`.
- Double-buffered update sequences are visible in `*_DB_PENDING`, `*_DB_TAKEN`, `*_DB_TAKEN_CLR`, VPG frame/immediate update pending fields, DP GSP send pending/active/deadline fields, and ALPM pending/immediate fields.

## State Model

The macros describe hardware state encoded in MMIO registers. Important state categories visible in this chunk include:

- AUX transaction state: software and link-service request/done bits, timeout state, RX overflow, HPD disconnect, invalid start/stop/sync conditions, reply byte counts, CP IRQ/update bits, and arbiter ownership.
- AUX physical/link timing state: DPHY transmit precharge/output-enable timing, receive windows, symbol period measurements, detection thresholds, and PHY wake go/pending/priority/ack fields.
- AUX GTC sync state: enable/configuration knobs, potential/definite error thresholds, lock acquisition/maintenance, lock lost/timeout/error status, retry limits, and ACK fields.
- VPG packet state: indexed generic packet bytes, generic packet frame/immediate update request and pending bits for slots 0-14, generic lock/conflict status, ISRC/MPEG payload bytes, and VPG memory power state.
- AFMT/audio state: audio layout/channel/stream selection, HDMI/DP audio packet controls, IEC 60958 channel status, audio CRC enable/result, FIFO overflow and enable-change status, audio test ramp configuration, and audio memory power state.
- DIG/HDMI/TMDS state: source selection, bypass, clock enables, FIFO reset/error, metadata and infoframe generation, HDMI ACR CTS/N values and readback, generic packet send controls, TMDS control-character patterns, DC balancer settings, and DIG disable/version state.
- DP link state: link enable/training/DPHY controls, stream timing and M/N values, VBID/MSA metadata, CRC/training status, secondary packet transmission, MST/MSE allocation, MSO, DSC, metadata transmission, ALPM, GSP scheduling, and AUX-less ALPM wake/FEC timing/interrupt state.

## Dependencies

This header depends on the generated ASIC register address headers and on AMDGPU display register helper macros used elsewhere. The chunk itself only provides field encodings; it does not provide register addresses, read/write helpers, or semantic validation.

Likely consumers include DCN link encoder, AUX, HDMI/DP stream encoder, audio formatter, packet generator, metadata, MST/MSE, ALPM, and diagnostics code that use these names through register tables and helper macros such as field set/get/read/write wrappers. Correct use requires pairing these masks with the matching DCN 3.1.4 register address definitions from the same generated register family.

## Risks

- Because this is generated hardware ABI data, changing any value can silently corrupt MMIO programming. A wrong shift/mask can affect unrelated bits in a hardware register.
- Several fields are status or acknowledgement bits, not ordinary configuration bits. Treating `*_ACK`, `*_CLR`, or interrupt clear fields as persistent configuration can lose events.
- Some fields alias the same bit under different semantic names, such as AUX arbiter request versus pending request fields. Consumers must respect the hardware-defined read/write semantics for each alias.
- The line range crosses register and address-block boundaries. Reviewing or regenerating only this chunk can miss adjacent fields required to complete the first and last registers.
- Wide masks such as `0xFFFF0000L`, `0xFF000000L`, and full high-bit masks require unsigned 32-bit handling by consumers. Sign extension or incorrect intermediate types can produce bad field values on some build paths.
- Repeated register templates for packet slots, GSP slots, ACR rates, MSE SAT entries, and TMDS lanes are easy to mistype in hand-written users. Slot number consistency matters.
- Some comments indicate empty register headings, notably `AFMT0_AFMT_INTERRUPT_STATUS`, with no fields in this chunk. This may be intentional generation output, but consumers should not assume every comment has associated macros.

## Unresolved Cross-Chunk References

- Lines before 36995 contain the start of `DP_AUX3_AUX_DPHY_TX_CONTROL`; this chunk only includes its final mask definitions and not the corresponding field shifts or register comment.
- Lines before this chunk likely contain earlier `DP_AUX3_*` AUX control, SW status/data, LS status/data, and DPHY TX definitions needed for a complete AUX3 view.
- Lines after 39388 contain the remainder of `VPG1_VPG_GSP_FRAME_UPDATE_CTRL`, including the remaining frame-update masks and probably later VPG1 registers.
- Address definitions for all registers are outside this `*_sh_mask.h` chunk and must be researched in the matching DCN 3.1.4 register address header.
- Runtime semantics for write-one-to-clear, read-only status, double-buffer timing, and hardware sequencing are not encoded here; they must be resolved from display driver users or hardware documentation.
