# Chunk Research: chunk_4b250dd83f0a_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 59230-61515

## Scope

This chunk is a generated register field shift/mask section for DCN 3.6 Azalia audio codec endpoint registers. It contains 2026 preprocessor definitions and no executable C functions, structs, enums, include directives, or inline helpers. The exposed API surface is a set of `#define` constants consumed by other AMDGPU DCN display/audio code when constructing, masking, or decoding register values.

The chunk starts in the middle of the `AZF0ENDPOINT6` output endpoint register group, covers the complete `AZF0ENDPOINT7` output endpoint group, covers complete input endpoint groups `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT5`, and ends in the middle of the `AZF0INPUTENDPOINT6` group.

## APIs and Register Macro Surface

Every definition follows the generated naming pattern:

`<REGISTER_OR_BLOCK>__<FIELD>__SHIFT`

or:

`<REGISTER_OR_BLOCK>__<FIELD>_MASK`

The `_SHIFT` macros provide bit offsets and the `_MASK` macros provide bit masks with an `L` suffix. Callers are expected to combine these with the matching register address definitions from neighboring DCN 3.6 ASIC register headers and with AMDGPU register access helpers/macros outside this chunk.

Visible register groups include:

- `AZF0ENDPOINT6_AZALIA_F0_*`: trailing output endpoint 6 pin/control/status fields beginning at `PIN_CONTROL_CODEC_CS_OVERRIDE_5`, including channel-status override words, association info, digital output status, LPIB snapshots, coding type, format-change state, wireless display identification, remote keepalive, audio enable/disable/format-change interrupt status, and endpoint fine-grain clock-gating repeat disable.
- `AZF0ENDPOINT7_AZALIA_F0_*`: a full output endpoint 7 register field set. It includes converter capabilities and format control, stream/channel IDs, digital converter control, stream format and supported size/rate parameters, stripe/ramp/GTC controls, pin capabilities, unsolicited response control, pin sense, widget control, speaker/channel controls, ACP data, audio descriptors 0-13, multichannel enable banks, lipsync and HBR response, sink info registers, hot-plug control, configuration defaults, IEC 60958 channel-status overrides, association info, LPIB snapshots, output status, format-change handling, wireless display identification, remote keepalive, audio interrupt status, and endpoint FGCG repeat disable.
- `AZF0INPUTENDPOINT0_AZALIA_F0_*` through `AZF0INPUTENDPOINT5_AZALIA_F0_*`: repeated full input endpoint field sets. Each includes input converter capabilities and format control, stream/channel ID, digital converter control, stream format capabilities, supported size/rate fields, input pin capabilities, pin control, multichannel enable banks, HBR response, channel allocation, hot-plug control, unsolicited response force, configuration default fields, LPIB snapshot fields, input status control, and HDMI/DP-style audio infoframe fields.
- `AZF0INPUTENDPOINT6_AZALIA_F0_*`: beginning of input endpoint 6. This chunk covers the input converter fields and starts `CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, but the mask definitions for that pin-capability block continue past the chunk end.

Important field families visible in this chunk:

- Audio format fields: number of channels, bits per sample, sample base divisor/multiple/rate, stream type, stream/channel IDs, supported stream formats, supported rate and bit-depth capabilities.
- Digital converter fields: `DIGEN`, validity/configuration bits, pre-emphasis, copyright/non-audio/professional flags, channel status category code (`CC`), and keepalive.
- Endpoint/pin presence and capability fields: connection-list, digital, power-control, latency/delay, pin-capabilities, `PRESENCE_DETECT_CAPABILITY`, ELD-valid, DP/HBR, HDMI, channel allocation, and configuration default bitfields.
- Multichannel routing fields: enable, mute, and channel ID fields for channels 0-7 split across two multichannel enable registers.
- Runtime status/interrupt fields: output/input activity, format-change notification, audio enabled/disabled/format changed flags and masks, unsolicited response force/payload, hot-plug audio enable, and LPIB snapshot state.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order:

1. Finish the tail of output endpoint 6.
2. Introduce `addressBlock: azf0endpoint7_endpointind`.
3. Emit all output endpoint 7 field constants in register order.
4. Introduce input endpoint address blocks 0 through 6.
5. Emit repeated input endpoint field constants for each block in endpoint order.

Any behavior comes from external code that includes this header and uses the masks/shifts to program hardware registers. This chunk itself performs no branching, reads, writes, initialization, validation, or locking.

## State and Data Model

The state modeled here is hardware register bit layout, not software-owned state. Each register field is represented by a pair of immutable preprocessor constants:

- A shift constant giving the least significant bit position.
- A mask constant giving the occupied bits in the register value.

The macros are compile-time constants and do not store data. Their correctness depends on alignment with the DCN 3.6 hardware specification and with the matching register address definitions elsewhere in the ASIC register headers.

The repeated endpoint structure is a notable data-model signal: output endpoints 6 and 7 and input endpoints 0-6 expose mostly parallel codec/converter/pin-control concepts, but with output-specific additions such as sink info, ACP data, audio descriptors, and IEC 60958 channel-status override fields.

## Dependencies and Integration

This header chunk depends on generated naming consistency across the AMDGPU ASIC register headers:

- Register address/offset definitions for the same `AZF0ENDPOINT*` and `AZF0INPUTENDPOINT*` names are expected in companion DCN 3.6 register definition headers.
- Driver code typically depends on matching `_SHIFT` and `_MASK` symbols by name when using common bitfield helpers.
- The values are hardware ABI data: other chunks in this same file define adjacent endpoints and field blocks, and source files under the AMD display/audio driver tree likely include this header indirectly through generated DCN register include stacks.

There are no local includes or explicit type dependencies in this line range.

## Risks

- Generated macro correctness is critical. A wrong mask or shift silently programs or decodes the wrong hardware bits and would not be caught by C type checking.
- The file contains many near-identical endpoint blocks. Copy/generation drift between endpoints could be hard to detect by review, especially for fields whose names differ only by endpoint number.
- Some field names include repeated tokens such as `AUDIO_ENABLED_MASK_MASK`, where the first `MASK` is part of the field name and the second is the macro suffix. This is valid but can confuse search scripts or simplistic macro-name parsers.
- Masks use long integer constants with an `L` suffix. Consumers must avoid assumptions about signedness or width outside the usual register helper conventions.
- This chunk begins and ends inside larger endpoint definitions. A chunk-only reader must not infer that endpoint 6 or endpoint 6 input definitions are complete from this report.
- Because this is a generated hardware header, manual edits are high risk unless synchronized with the generator and hardware register source data.

## Unresolved Cross-Chunk References

- Lines before 59230 contain earlier `AZF0ENDPOINT6` output endpoint fields, including the beginning of the IEC 60958 channel-status override sequence. This chunk only sees override registers 5-8 and the following endpoint 6 tail.
- Lines after 61515 continue `AZF0INPUTENDPOINT6_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`; this chunk stops after the first mask in that block, so the rest of the masks and the remaining input endpoint 6 registers are unresolved here.
- The matching register address definitions are not visible in this chunk. Validation of whether every mask/shift pair has a corresponding register offset must be performed against companion generated headers or other chunks.
- Uses of these macros by AMDGPU display/audio implementation code are outside this chunk. This report cannot identify which fields are actively programmed, read-only, write-only, or unused by the driver without cross-referencing consumers.
