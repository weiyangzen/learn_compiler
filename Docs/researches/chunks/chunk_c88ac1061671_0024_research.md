# Chunk Research: chunk_c88ac1061671_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`  
Line range: 57745-60106

## Scope And Role

This chunk is a generated AMD DCN 3.1.5 ASIC register shift/mask header slice for Azalia/HDA display-audio endpoint registers. It contains only preprocessor constants and register/address-block comments. There are no functions, structs, executable statements, or local include dependencies in this span.

The range starts in the tail of the `AZF0ENDPOINT4` output endpoint pin-control block, covers complete `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7` output endpoint blocks, then covers all visible `AZF0INPUTENDPOINT0` input endpoint definitions and the beginning of `AZF0INPUTENDPOINT1`. The line range ends on the first shift macro for `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_CONTROL_CHANNEL_STREAM_ID`, so the input endpoint 1 channel/stream ID register is incomplete in this chunk.

The macros define bit offsets and masks with the standard generated naming shape:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers use these constants with register address definitions and AMDGPU/DCN register helpers elsewhere to compose or decode 32-bit hardware register values.

## APIs And Data Defined

This chunk exposes compile-time register-field APIs for several repeated Azalia endpoint namespaces:

- `AZF0ENDPOINT4` tail: output pin-control fields from `WIDGET_CONTROL` through audio enable/disable/format-change interrupt status. It includes channel/speaker allocation, ACP data, audio descriptors 0-13, multichannel controls, lipsync/HBR response, sink info, hot-plug control, unsolicited response forcing, default configuration response, IEC 60958 channel-status overrides, association info, LPIB snapshots, coding type, format-change status, wireless display identification, remote keepalive, and endpoint audio interrupt status.
- `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7`: complete output endpoint blocks. Each block defines converter-side fields for debug, audio widget capabilities, converter format, channel/stream ID, digital converter flags, stream formats, supported sample sizes/rates, stripe control, ramp rate, GTC embedding, GTC offset debug, and GTC counter delta/min/max. Each also defines pin-side capabilities and controls mirroring the endpoint 4 tail plus unsolicited response and pin-sense fields.
- `AZF0INPUTENDPOINT0`: complete visible input endpoint block. It defines input converter debug/capability/control fields, input pin capability/control fields, input multichannel enable fields for channels 0-7, HBR response, channel allocation, hot-plug control, unsolicited response force, default configuration response, LPIB snapshot/value/timer fields, input status-control fields, and audio infoframe fields.
- `AZF0INPUTENDPOINT1` beginning: input converter debug, input converter audio widget capabilities, converter format fields, and the first `CHANNEL_ID` shift for channel/stream ID. The matching `STREAM_ID` shift and masks are outside the chunk.

The exposed data is entirely numeric constants: bit positions such as `0x0`, `0x4`, `0x8`, `0x10`, `0x1f`, and masks such as `0x00000001L`, `0x000000F0L`, `0x00FF0000L`, `0x80000000L`, and `0xFFFFFFFFL`.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is the generated structural order:

- Comment lines identify the current register or `addressBlock`.
- Each register heading is followed by shift macros for every field, then mask macros for fields that have masks in this generated header.
- Output endpoint blocks repeat in endpoint-number order: endpoint 4 tail, then full endpoint 5, endpoint 6, and endpoint 7.
- Input endpoint blocks follow the output endpoint blocks and switch to the `AZF0INPUTENDPOINT*` namespace and input-specific pin/control fields.

Runtime behavior such as register read-modify-write operations, hot-plug handling, interrupt servicing, HBR enabling, LPIB polling, GTC timing updates, or infoframe parsing is implemented by consumers outside this header range.

## State And Invariants

- This header slice declares no mutable C state. It describes hardware state indirectly through bit-field constants for endpoint MMIO or indirect registers.
- Most registers are modeled as 32-bit values. Full-register payloads use `0xFFFFFFFFL`; packed byte fields use masks like `0x000000FFL`, `0x0000FF00L`, `0x00FF0000L`, and `0xFF000000L`.
- Shift and mask pairs must remain consistent. For example, channel IDs generally occupy 4-bit fields at shifts 0, 4, 8, 12, 16, 20, 24, or 28, and mask constants match those positions.
- Output endpoints 5-7 are expected to be field-compatible. The endpoint number changes in the macro prefix, but register names, field names, shifts, and masks are mechanically repeated.
- Output pin multichannel controls use paired-channel naming in `MULTICHANNEL_ENABLE` (`MULTICHANNEL01`, `23`, `45`, `67`) and odd-channel naming in `MULTICHANNEL_ENABLE2` (`MULTICHANNEL1`, `3`, `5`, `7`). Input pin multichannel controls instead enumerate individual channels 0-3 in `MULTICHANNEL_ENABLE` and channels 4-7 in `MULTICHANNEL_ENABLE2`.
- Endpoint audio interrupt status registers use a consistent pattern: flag at bit 0, mask-enable at bit 4, and type at bit 8 for enabled, disabled, and format-changed events.
- Input status-control exposes input activity, channel layout, and unsolicited-response enable bits; input infoframe packs channel count, channel allocation, byte 5, and validity into one register.

## Dependencies

- Register address macros and base/index definitions are not in this chunk. They are expected in paired generated offset headers for DCN 3.1.5 and in the broader AMD ASIC register header stack.
- Driver code under AMDGPU/DCN must pair these shift/mask constants with the corresponding register offsets and access helpers. This chunk alone cannot perform register access.
- Semantic interpretation depends on Azalia/HDA codec register layout, HDMI/DisplayPort audio, IEC 60958 channel status, ACP packets, HBR audio, lipsync response data, EDID/sink identity data, LPIB buffer position reporting, and AMD DCN endpoint register contracts.
- `addressBlock` comments name generated register blocks such as `azf0endpoint5_endpointind`, `azf0endpoint6_endpointind`, `azf0endpoint7_endpointind`, `azf0inputendpoint0_inputendpointind`, and `azf0inputendpoint1_inputendpointind`; their address mapping is outside the line range.
- Access semantics such as read-only, write-only, sticky status, write-one-to-clear, reset value, and side effects are not represented by these macros and must come from generated register metadata or hardware documentation.

## Risks And Edge Cases

- The chunk begins after the start of `AZF0ENDPOINT4`; converter fields, pin capability fields, unsolicited response, and pin-sense definitions for endpoint 4 are in an earlier chunk. A per-endpoint summary for endpoint 4 must merge adjacent chunks.
- The chunk ends in the middle of `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_CONTROL_CHANNEL_STREAM_ID`. The `STREAM_ID` shift, channel/stream masks, later digital converter fields, input pin fields, status control, and infoframe fields for input endpoint 1 are not visible here.
- The macro names are long and highly repetitive. A copy/paste mistake between endpoint numbers can still compile if the wrong endpoint macro exists, but it would program or decode the wrong hardware namespace.
- Several masks use the `L` suffix. Kernel register helpers normally operate on unsigned 32-bit values, but ad hoc signed arithmetic with masks such as `0x80000000L` or `0xFFFFFFFFL` can be brittle across C type widths.
- This chunk does not distinguish configuration bits from status bits. Fields such as interrupt flags, format-changed status, hot-plug/audio-enabled status, GTC delta counters, LPIB snapshots, and input activity should not be treated uniformly as simple writable configuration.
- Byte-packed sink description, audio descriptor, ACP, and infoframe fields rely on the register-defined byte order. The macros show positions only; they do not validate descriptor semantics.
- Generated repetition makes local visual review weak at detecting systematic generator errors. If one field width or shift is wrong in the source generator, the same error could be replicated across endpoints 5-7.

## Unresolved Cross-Chunk References

- The beginning of `AZF0ENDPOINT4` is before line 57745 and is needed for a complete endpoint 4 view.
- The remainder of `AZF0INPUTENDPOINT1` begins after line 60106 and is needed for complete input endpoint 1 channel/stream, digital converter, pin-control, status, and infoframe definitions.
- The paired register offset/address file for DCN 3.1.5 is required to map these shift/mask names to actual hardware register addresses.
- Higher-level driver code that consumes these macros for display audio setup, hot plug, sink capability programming, HBR, GTC presentation timing, LPIB tracking, input activity, infoframe handling, and interrupt processing is outside this header slice.
- Hardware access attributes and reset values are not encoded in this shift/mask header and remain unresolved from this chunk alone.
- This is only the requested chunk report; it does not merge per-file findings and does not edit or mark any checklist item.
