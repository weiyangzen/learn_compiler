# Chunk Research: chunk_26d3385b39d4_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`  
Line range: 56869-59215

## Scope And Role

This chunk is part of a generated AMD DCN 3.1.2 ASIC register shift/mask header. It contains C preprocessor constants for Azalia/HDA audio endpoint register fields, not executable code. The constants define bit positions (`__SHIFT`) and bit masks (`_MASK`) used by driver code to pack, clear, update, and decode hardware register fields for display audio output endpoints and input endpoints.

The range starts inside the `AZF0ENDPOINT4` block, covers complete `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7` output endpoint blocks, then covers `AZF0INPUTENDPOINT0` and the beginning of `AZF0INPUTENDPOINT1`. The line range ends after the first `INPUT_STATUS_CONTROL` shift macro for input endpoint 1, so the final input status register definition is incomplete in this chunk.

## APIs And Entry Points

- Output endpoint 4 tail macros: sink description registers, hot-plug/audio enable control, unsolicited response force, default configuration response, multichannel mode/enable, IEC 60958 channel-status override fields, association/digital-output/LPIB/coding/format-change/wireless-display/remote-keepalive fields, and audio enable/disable/format-change interrupt status fields.
- Complete output endpoint blocks for `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7`. Each block exposes the same register-field API pattern for:
  - converter capabilities and controls: widget capabilities, converter format, channel/stream ID, digital converter flags, stream formats, supported rates, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max;
  - pin capabilities and controls: pin widget capabilities, pin capabilities, unsolicited response, pin sense, widget output enable, channel/speaker allocation, audio descriptor registers 0-13, multichannel enables, lipsync response, HBR response, sink info registers 0-8, hot-plug control, default config response, channel-status overrides, association info, output status, LPIB snapshots, coding type, format change, wireless display identification, remote keepalive, and endpoint audio interrupt status.
- Input endpoint 0 macros: input converter capability/control fields, input pin capability/control fields, multichannel enable fields, HBR/channel allocation/hot-plug/unsolicited response/default config/LPIB fields, input status control fields, and infoframe fields.
- Input endpoint 1 macros begin with the same input converter and input pin structure as input endpoint 0, but the chunk stops before the full `INPUT_STATUS_CONTROL` register and before any subsequent `INFOFRAME` fields.

These macros are the public API surface of this header section. Callers usually combine them with register access helpers elsewhere in the AMDGPU/DCN codebase, for example by shifting values with `__SHIFT` and masking with `_MASK`.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is structural and generated:

- Comment lines name each hardware register or address block.
- For each register, one or more `#define` macros assign bit offsets for fields using the `__FIELD__SHIFT` naming form.
- Corresponding `__FIELD_MASK` or `_MASK` macros define the field masks in the 32-bit register value.
- Output endpoints 5, 6, and 7 repeat a nearly identical sequence, allowing endpoint-indexed driver code or generated tables to reference endpoint-specific symbols.
- Input endpoints use a separate `AZF0INPUTENDPOINT*` namespace and mirror a smaller input-specific subset: input converter setup, input pin setup, multichannel input state, HBR, channel allocation, hot plug, LPIB, status, and infoframe handling.

Because this is a macro header, any actual branch behavior, polling, interrupts, or register write sequencing is implemented by consumers outside this line range.

## State And Invariants

- No C objects, functions, mutable variables, or persistent runtime state are declared here. Hardware state is represented indirectly by named bit fields in MMIO or indirect endpoint registers.
- Each field is represented by a shift/mask pair. The invariant is that masks must match shifts and field widths exactly; downstream register helpers rely on these constants being mechanically correct.
- Register values are 32-bit-wide in practice. Many full-register fields use `0xFFFFFFFFL`; single-bit flags use masks such as `0x00000001L`, `0x00000010L`, `0x10000000L`, or `0x80000000L`.
- Repeated endpoint blocks are expected to remain field-compatible. The endpoint number changes in the macro prefix, but field names and mask values are generally identical across output endpoints 5-7.
- Output multichannel fields use both paired-channel naming (`MULTICHANNEL01`, `23`, `45`, `67`) and odd-channel secondary enables (`MULTICHANNEL1`, `3`, `5`, `7`) depending on the register. Input multichannel fields enumerate channels 0-3 in `MULTICHANNEL_ENABLE` and 4-7 in `MULTICHANNEL_ENABLE2`.
- Interrupt status registers follow the same field layout for enable, disable, and format-change events: flag at bit 0, mask bit at bit 4, and type at bit 8.

## Dependencies

- This header depends on the wider generated ASIC register header set for actual register addresses and register access metadata. The current file supplies shifts and masks only.
- Driver code elsewhere in `drivers/gpu/drm/amd` must include this file through the AMDGPU/DCN register header stack and pair these macros with address macros from related files.
- Semantic meaning comes from Azalia/HDA, HDMI/DP audio, IEC 60958 channel status, HBR audio, lipsync, EDID/sink info, LPIB, and AMD DCN endpoint register contracts.
- The `addressBlock` comments identify generated register address blocks such as `azf0endpoint5_endpointind`, `azf0endpoint6_endpointind`, `azf0endpoint7_endpointind`, `azf0inputendpoint0_inputendpointind`, and `azf0inputendpoint1_inputendpointind`; address definitions for those blocks are outside this chunk.
- The macros use only the C preprocessor and integer constants. There are no local includes, types, or helper functions in this span.

## Risks And Edge Cases

- The chunk starts at `AZF0ENDPOINT4_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO3`, so endpoint 4 converter controls, pin capabilities, audio descriptors, and sink info registers 0-2 are in an earlier chunk. Any endpoint 4 summary must merge with that prior range.
- The chunk ends after `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL__INPUT_ACTIVITY__SHIFT`; its remaining shift fields, masks, and likely `INFOFRAME` definitions are in the next chunk. Consumers must not infer the full register layout from this chunk alone.
- Generated macro names are long and similar. Copying an endpoint 5 macro into endpoint 6 or 7 code would compile if the symbol exists but would target the wrong register namespace.
- The `L` suffix on masks means constants have type `long`; this is conventional in these headers, but callers should still use unsigned or register-width-safe operations when composing 32-bit MMIO values.
- Full-register masks such as `0xFFFFFFFFL` can be sign-extended on platforms where `long` is 32-bit if used carelessly in signed expressions. Kernel code usually handles register values as unsigned 32-bit values, but ad hoc arithmetic could be brittle.
- Several status/control registers include force or interrupt mask bits (`UNSOLICITED_RESPONSE_FORCE`, `AUDIO_*_INT_STATUS`, `FORMAT_CHANGED`, input status unsolicited-response enables). Misusing masks as write-one-to-clear or simple RW fields would be a hardware-semantics bug; this chunk does not encode access type.
- Audio descriptor and sink-info registers pack byte fields. Endianness and byte ordering are implicit in the documented register layout and are not explained by the macros.
- Endpoint blocks are highly repetitive; a generator error would propagate across endpoints and be hard to detect by local inspection because the repeated layouts look intentional.

## Unresolved Cross-Chunk References

- Register address macros, base addresses, access methods, and any `REG_SET`, `REG_GET`, or indirect endpoint access helpers are outside this chunk.
- The beginning of the `AZF0ENDPOINT4` block is before line 56869 and is needed to understand endpoint 4 as a complete output endpoint.
- The completion of `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL` and likely input endpoint 1 infoframe macros are after line 59215.
- The driver routines that program display audio, handle hot plug, parse sink capabilities, process audio interrupts, and manage input audio status are outside this header range.
- Hardware access semantics such as read-only, write-only, sticky status, write-one-to-clear, and reset values are not represented here and must come from register documentation or generated metadata outside the shift/mask header.
- This is only a chunk report. It does not merge adjacent reports and does not mark any checklist item complete.
