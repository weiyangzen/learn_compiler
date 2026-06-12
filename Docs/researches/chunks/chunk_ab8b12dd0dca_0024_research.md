# Chunk Research: chunk_ab8b12dd0dca_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 56976-59352

## Scope

This chunk is a generated AMD DCN 3.1.6 register shift/mask header slice. It contains only preprocessor constants and register-heading comments; it defines no functions, structs, enums, storage, or executable control flow.

The range is focused on Azalia HDMI/DisplayPort audio codec endpoint indirect registers. It begins at the last mask for endpoint 1 audio descriptor 2, then covers the rest of endpoint 1 pin/audio status fields, complete endpoint 2-4 converter and pin-control field definitions, and the beginning of endpoint 5 through the first two `SINK_INFO7` shifts.

## APIs And Data Defined

The chunk contributes the generated field API used by AMD register helpers:

- `<REGISTER>__<FIELD>__SHIFT` constants describe field bit positions.
- `<REGISTER>__<FIELD>_MASK` constants describe the field bit masks in the 32-bit register value.

The visible register families are:

- Endpoint 1 pin-control tail: audio descriptors 2-13, multichannel enable/mute/channel-id controls, lipsync response, HBR capability/enable, sink manufacturer/product/port/description fields, hot-plug audio enable, forced unsolicited response payload, default pin configuration, IEC 60958 channel-status overrides, association info, digital output status, LPIB snapshot/current/timer, coding type, format-change status/ack/reason/response, wireless display identification, remote keepalive, and audio enabled/disabled/format-change interrupt status.
- Endpoint 2, endpoint 3, and endpoint 4 complete repeated blocks: converter debug, converter widget capabilities, converter format, channel/stream id, digital converter flags, supported stream/rate/size capabilities, stripe and ramp controls, GTC embedding/debug/counter deltas, pin widget/capability parameters, unsolicited response, pin sense, widget control, speaker allocation, ACP data, audio descriptors 0-13, sink info, hot plug, default configuration, channel-status overrides, LPIB, coding, format-change, keepalive, and audio interrupt/status fields.
- Endpoint 5 partial block: converter debug/capabilities/format/digital/GTC fields, pin parameters, unsolicited/pin/widget/channel/ACP/audio descriptor fields, multichannel enable, lipsync/HBR, and sink info 0 through partial sink info 7.

These macros are not a user-facing C API, but they are part of the low-level compile-time API consumed by generated `SF(...)`, `FN(...)`, and register read/write helper tables. The companion offset/header data provides the endpoint index/data registers and indirect register addresses; this file provides only bit layout.

## Control Flow

There is no direct control flow in this slice. Runtime flow is implied by consumers that program Azalia audio:

- Resource construction for DCN 3.1.6 includes this header through `dcn316_resource.c`, builds `audio_regs[]`, `audio_shift`, and `audio_mask`, and constructs audio instances with `dce_audio_create()`.
- Driver audio code selects an audio endpoint instance, writes an Azalia indirect register index, and reads or updates the endpoint data register using the shift/mask pair for the requested field.
- Hardware sequencing outside this header decides when to update converter format, stream/channel ids, digital converter flags, multichannel state, HBR, hot-plug/audio enable, LPIB snapshots, unsolicited responses, and interrupt status/ack fields.

Endpoint 2-4 are complete repeated units in this chunk, so their register programming flows can be understood locally at the field-layout level. Endpoint 1 and endpoint 5 depend on adjacent chunks for the full per-endpoint register set.

## State And Data Effects

The macros are compile-time constants and mutate no C state by themselves. When used by register helpers, they describe hardware state in the Azalia audio endpoint block:

- Converter state: number of channels, bits per sample, sample rate base/divisor/multiple, stream type, stream id, channel id, digital converter enable/status flags, channel count, keepalive, supported formats/rates, stripe capability/control, ramp rate, and GTC presentation time embedding/counter deltas.
- Pin capability and response state: widget capabilities, pin capabilities, unsolicited response tag/enable, pin sense, widget output enable, speaker allocation/channel fields, ACP packet data, audio descriptors, HBR capability/enable, lipsync values, and EDID-like sink identity/description fields.
- Routing and stream metadata state: multichannel enable/mute/channel-id maps, default pin configuration, IEC 60958 channel-status override bytes, coding type, LPIB position/snapshot/timer fields, and wireless display identification.
- Event and status state: hot-plug audio enable, forced unsolicited response payload/trigger, format changed flag/ack/reason/response, remote keepalive capability/enable, audio enable status, and audio enabled/disabled/format-changed interrupt flag/mask/type fields.

Several fields are status, capability, or event/ack bits rather than ordinary configuration bits. Correct behavior depends on driver code using the masks with the appropriate read/write semantics from hardware documentation.

## Dependencies

- The file-level include guard and SPDX header are outside this line range.
- Register offsets and base indices for DCN 3.1.6 live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`.
- DCN 3.1.6 display resource code includes this header in `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`; that file defines audio register arrays for instances 0-6, exposes `num_audio = 5` in resource caps, and creates audio objects via `dce_audio_create()`.
- The actual audio programming logic and common audio register macros are outside this chunk, notably under `sources/linux/drivers/gpu/drm/amd/display/dc/dce/`.
- The numeric values are generated hardware contract data. Validation requires the ASIC register specification or the generator source, neither of which is visible in this chunk.

## Risks And Invariants

- The chunk starts and ends mid-register. Line 56976 is only the `DESCRIPTOR_BYTE_2_MASK` for endpoint 1 audio descriptor 2, while line 59352 stops before the remaining endpoint 5 `SINK_INFO7` shifts/masks and `SINK_INFO8`.
- Repetition is high-risk: endpoint 2, 3, 4, and 5 definitions differ mainly by endpoint number, so a single copied endpoint prefix, field name, shift, or mask error can silently target the wrong audio endpoint or bitfield.
- The shift/mask pairs must stay consistent with each other and with the matching indirect register offset names. Mismatches can compile successfully but pack or decode the wrong hardware bits.
- Many fields use tightly packed HDA/Azalia semantics: channel ids are 4-bit nibbles, description bytes are 8-bit lanes, default configuration uses several adjacent 4/6/2-bit fields, and interrupt status fields separate flag, mask, and type bits. Callers must bound values before packing.
- Status/capability fields such as `*_CAPABILITY`, `*_PRESENT`, `*_STATUS`, `PIN_SENSE`, `AUDIO_ENABLE_STATUS`, and interrupt flags should not be treated as freely writable configuration.
- Event/ack fields such as forced unsolicited response, format change acknowledgement, LPIB snapshot lock, and GTC counter clear/change indicators may require specific write-one or ordered read/write behavior outside this header.

## Unresolved Cross-Chunk References

- Endpoint 1 converter fields and the beginning of endpoint 1 audio descriptor 2 are before this chunk.
- Endpoint 5 sink info 7 masks, sink info 8, hot-plug/default/multichannel2/channel-status/LPIB/coding/format/keepalive/audio status fields, and later endpoints are after this chunk.
- The companion offset definitions and endpoint indirect index/data register definitions are outside this chunk.
- The higher-level audio implementation that interprets these fields, handles HDA/Azalia verbs, updates sink information, and sequences interrupt acknowledgements is outside this generated header.
- The generator or hardware register specification needed to prove field semantics and read/write access classes is not present in the requested range.
