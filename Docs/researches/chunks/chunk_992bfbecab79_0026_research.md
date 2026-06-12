# Chunk Research: chunk_992bfbecab79_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 61675-62727

## Scope

This chunk is the final slice of the generated DCN 3.1.6 shift/mask header. It contains preprocessor constants for Azalia F0 codec input endpoint register fields. There are no functions, structs, enums, storage objects, or executable statements in this range.

The range begins in the tail of `AZF0INPUTENDPOINT3` input status/infoframe definitions, then covers complete repeated field definitions for `AZF0INPUTENDPOINT4`, `AZF0INPUTENDPOINT5`, `AZF0INPUTENDPOINT6`, and `AZF0INPUTENDPOINT7`. It ends with the file-level `#endif`.

## APIs And Data Defined

The exported API surface is a set of `#define` constants named:

- `AZF0INPUTENDPOINTn_<REGISTER>__<FIELD>__SHIFT`
- `AZF0INPUTENDPOINTn_<REGISTER>__<FIELD>_MASK`

These macros describe bit positions and bit masks for 32-bit Azalia/HD Audio codec input endpoint registers. Consumers combine the matching `__SHIFT` and `_MASK` definitions with the register offsets from the paired `dcn_3_1_6_offset.h` file to extract or program individual fields.

Visible register families include:

- Endpoint 3 tail: `INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL` final mask and `INPUT_PIN_CONTROL_INFOFRAME` fields.
- Endpoint 4 through endpoint 7 converter fields: debug, audio widget capabilities, converter format, channel/stream ID, digital converter control, stream format capabilities, and supported size/rate capabilities.
- Endpoint 4 through endpoint 7 pin parameter fields: audio widget capabilities and pin capabilities such as impedance sense, jack detection, HDMI/DP capability, VREF control, and EAPD capability.
- Endpoint 4 through endpoint 7 pin control fields: unsolicited response enable/force, input pin sense, widget input enable, multichannel enable banks, HBR response, channel allocation, hot-plug/audio enable, configuration default, LPIB snapshot/data/timer snapshot, input status, and infoframe fields.

The repeated endpoint blocks use the same field layout with only the endpoint number changed. Common patterns include:

- Audio widget capability fields at low bits for channel capability, amplifier presence, format/stripe/processing capabilities, unsolicited response capability, connection list, digital/power/LR-swap flags, delay bits at `0x10`, and type bits at `0x14`.
- Converter format fields for number of channels, bits per sample, sample base divisor/multiple/rate, and stream type.
- Digital converter fields for `DIGEN`, validity/configuration/pre-emphasis/copyright/non-audio/professional/level flags, channel status `CC`, and `KEEPALIVE`.
- Multichannel enable registers split channels 0-3 and 4-7 into enable, mute, and 4-bit channel-id fields.
- Infoframe fields for channel count, channel allocation, byte 5, and validity.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor range contains no conditional branches except that the final line closes the file's include guard with `#endif`.

The only meaningful ordering is generated register-map order:

1. Finish endpoint 3 input status/infoframe field definitions.
2. Define the `azf0inputendpoint4_inputendpointind` address block.
3. Define the same converter and pin field groups for endpoints 4, 5, 6, and 7.
4. Close the header include guard.

Runtime sequencing, polling, interrupt handling, and register read/write decisions are all in consumers of this header.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read registers, write registers, take locks, or mutate driver state.

The constants indirectly affect hardware behavior when AMDGPU display/audio code uses them with register access helpers. Incorrect values here could cause code to read or write the wrong bitfields for HDMI/DP audio input endpoints, including stream format reporting, digital converter state, jack/presence status, unsolicited response generation, hot-plug/audio enable state, multichannel mapping, HBR capability, LPIB snapshots, and infoframe status.

Because masks and shifts are separate macros, the core invariant is that every field's mask matches its shift and width. For example, 1-bit flags use single-bit masks at the shifted position, 4-bit channel IDs occupy nibble masks, and full-register payloads such as stream formats or LPIB use `0xFFFFFFFFL`.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h` supplies the matching register address macros for these field definitions.
- AMDGPU DCN display/audio code includes generated ASIC register headers through the DCN 3.1.6 register tables and uses these macros with register read/modify/write helpers.
- Azalia/HD Audio and HDMI/DisplayPort audio programming code supplies the semantic interpretation of fields such as channel allocation, HBR enable, unsolicited response payloads, and LPIB state.
- The file depends on generated-header naming consistency: endpoint number, register name, field name, and `__SHIFT`/`_MASK` suffixes must match consumer macro expansion patterns.
- Hardware register database generation is an external dependency. This source slice alone cannot prove that a mask value matches the ASIC specification.

## Risks And Invariants

- Boundary risk: line 61675 is only the final `_MASK` macro for endpoint 3 `INPUT_STATUS_CONTROL`; the corresponding register comment, earlier shifts, and earlier masks are before this chunk.
- Boundary risk: this chunk starts in endpoint 3 and then moves into endpoint 4, so tools that expect every chunk to begin at a register-group boundary need cross-chunk context.
- The repeated endpoint 4-7 blocks are highly similar. A generation or copy error can be hard to see because only the endpoint number should differ across most lines.
- Mask/shift pairing is critical. A correct mask with a wrong shift, or a correct shift with a wrong mask width, would corrupt field extraction and register programming.
- Some masks span high bits, such as `INFOFRAME_VALID_MASK` and `PRESENCE_DETECT_MASK` at `0x80000000L`; signed or width-sensitive handling in consumers must keep these values as unsigned-style bit masks.
- Multichannel enable fields pack multiple logical channels into one register. Any off-by-nibble mask or shift can remap, mute, or enable the wrong audio channel.
- Hot-plug and unsolicited response fields can affect event delivery. Incorrect values could produce missed audio hot-plug/status notifications or spurious unsolicited responses.
- LPIB and snapshot fields expose position/timer state. Wrong full-width masks or lock/wrap-count masks would break stream-position reporting.
- This header only defines field layouts. Correct behavior still depends on the matching offset header and the consumer code using the correct endpoint instance.

## Unresolved Cross-Chunk References

- The earlier endpoint 3 definitions, including the start of `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL`, are before this chunk.
- The file license, include guard opening, and all prior register blocks are outside this range.
- Register offsets for all visible fields are in the paired offset header, not in this shift/mask chunk.
- Consumer-side read/write helpers, audio endpoint selection, interrupt routing, polling loops, and hardware sequencing are outside this file.
- The chunk ends at the final `#endif`; there are no later in-file field definitions to resolve after endpoint 7.
