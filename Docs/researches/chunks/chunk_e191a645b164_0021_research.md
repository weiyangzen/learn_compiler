# Chunk Research: chunk_e191a645b164_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 49571-51910

## Scope

This chunk is part of a generated AMD DCN 3.0.1 ASIC register shift/mask header. It contains only preprocessor constants: register-field `__SHIFT` values and matching `_MASK` values for Azalia F0 audio endpoint and input endpoint indirect register blocks. There are no functions, structs, enums, storage definitions, or executable control paths in this slice.

The chunk begins mid-register with the final masks for `AZF0ENDPOINT4_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_3`, continues through the tail of endpoint4, contains complete output endpoint blocks for endpoint5, endpoint6, and endpoint7, then contains input endpoint0 and input endpoint1, and ends partway through input endpoint2 pin audio-widget capability masks.

## APIs And Exports

The exported surface is a large set of C preprocessor macros consumed by AMDGPU display/audio code that needs to compose or decode register values. Each register field generally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask as a long integer literal.

The visible macro families include:

- Endpoint4 tail macros for channel-status override fields, pin association/status, LPIB snapshot/LPIB timer fields, format-change status, wireless display identification, remote keepalive, audio enable state, and audio enabled/disabled/format-changed interrupt status.
- Complete `addressBlock: azf0endpoint5_endpointind` beginning at line 49665.
- Complete `addressBlock: azf0endpoint6_endpointind` beginning at line 50209.
- Complete `addressBlock: azf0endpoint7_endpointind` beginning at line 50753.
- Complete `addressBlock: azf0inputendpoint0_inputendpointind` beginning at line 51297.
- Complete `addressBlock: azf0inputendpoint1_inputendpointind` beginning at line 51555.
- Partial `addressBlock: azf0inputendpoint2_inputendpointind` beginning at line 51813 and ending mid pin audio-widget capability mask set at line 51910.

For output endpoint5/6/7, the repeated public macro groups cover converter parameters, converter controls, pin parameters, pin controls, channel-status overrides, pin association/status, LPIB, format change, keepalive, and audio interrupt status. For input endpoint0/1 and the visible part of input endpoint2, the macro groups cover input converter parameters/controls and input pin parameters/controls.

## Register Families

Endpoint4 tail:

- `PIN_CONTROL_CODEC_CS_OVERRIDE_4` through `_8` define IEC 60958 channel-status fields such as sampling frequency coefficient, MPEG surround info, CGMS-A, validity, and channel numbers.
- Pin-level fields include association info, digital output active status, LPIB snapshot lock and wrap count, raw LPIB, LPIB timer snapshot, coding type, format changed status/reason/response, wireless display identification, and remote keepalive capability/enable.
- Audio status interrupt groups expose flag, mask, and type fields for enabled, disabled, and format-changed events.

Endpoint5/6/7 output endpoint blocks:

- `CODEC_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` describes capabilities including channel support, amplifier presence, format override, stripe, processing widget, unsolicited response, connection list, digital, power control, LR swap, delay, and widget type.
- `CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT` encodes number of channels, bits per sample, sample base divisor/multiple/rate, and stream type.
- `CODEC_CONVERTER_CONTROL_CHANNEL_STREAM_ID` maps channel ID and stream ID.
- `CODEC_CONVERTER_CONTROL_DIGITAL_CONVERTER` exposes digital enable and IEC-style status bits including validity, pre-emphasis, copy, non-audio, professional, level, category code, and keepalive.
- Stream format, supported size/rate, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max macros provide ancillary converter programming fields.
- Pin parameter/control groups cover pin capabilities, unsolicited response, pin sense, widget control, speaker/channel routing, 14 audio descriptors, multichannel enable and mute/channel-id maps, lipsync, HBR capability/enable, sink info bytes/manufacturer/product descriptors, hot-plug control, forced unsolicited responses, configuration defaults, multichannel mode, IEC channel-status override registers, pin association, digital output status, LPIB, format change, wireless display, remote keepalive, and audio event interrupt fields.

Input endpoint0/1 and partial input endpoint2:

- Input converter capability/control groups mirror the output converter format, channel-stream ID, digital converter, stream format, and supported size/rate definitions, but with `AZF0INPUTENDPOINT*` prefixes.
- Input pin parameter groups expose audio widget and pin capability fields.
- Input pin control groups include unsolicited response, input pin sense, widget control, multichannel enable maps, HBR capability/enable, channel allocation, hot-plug/audio-enabled state, forced unsolicited response, configuration defaults, LPIB snapshot/LPIB timer, input status control, and infoframe fields.
- The input endpoint2 block is incomplete in this chunk; only converter parameter/control groups, supported size/rate, and the start of `CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` are visible.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration ordering in the header:

1. Finish a register block from the previous chunk for endpoint4.
2. Emit consecutive per-register `//` comments followed by their field shift and mask macros.
3. Repeat the same generated schema for endpoint5, endpoint6, and endpoint7 output endpoints.
4. Switch to input endpoint address blocks and repeat the input endpoint schema.
5. End while still inside input endpoint2 pin capability definitions.

Consumers control behavior elsewhere by including this header and using the macros in read/modify/write helpers. Those consumers are outside this chunk.

## State And Data Model

The state represented here is hardware register layout state, not software-owned mutable state. Each macro encodes one stable bitfield location in a 32-bit Azalia F0 register.

Important data patterns:

- Single-bit flags use masks such as `0x00000001L`, `0x00000010L`, or `0x80000000L` with matching shifts.
- Multi-bit fields use contiguous masks, for example channel IDs/numbers with nibble masks, configuration-default fields across bytes/nibbles, category-code fields, and full-register payloads with `0xFFFFFFFFL`.
- Endpoint5/6/7 are structurally duplicated with only the endpoint number changing, which indicates multiple hardware endpoint instances sharing the same register layout.
- Input endpoint0/1 are likewise duplicated; input endpoint2 follows the same pattern but continues beyond this chunk.

## Dependencies

This header depends on the surrounding generated ASIC register ecosystem:

- Address macros and register offsets are expected to be in sibling generated headers for DCN 3.0.1, while this file provides only shifts and masks.
- DRM AMD display/audio implementation code likely depends on these exact macro names through register helper macros that combine address, shift, and mask definitions.
- The naming and field semantics depend on the hardware register specification for DCN 3.0.1 Azalia F0 endpoint and input endpoint indirect blocks.
- The file-level include guards and any top-level includes are outside this chunk.

No local includes, type declarations, or helper macro definitions are visible in this line range.

## Risks

- Generated macro duplication means a single bad generated field can be copied across endpoint5/6/7 or input endpoint instances. Manual review should compare repeated endpoint layouts mechanically rather than by eye.
- The chunk starts and ends inside logical register/address-block context. Merge-time research must preserve the adjacent chunks to avoid treating partial endpoint4 and endpoint2 data as complete.
- Macro names are long and differ only by endpoint number or `INPUT`/non-`INPUT`; accidental use of an output endpoint macro for an input endpoint, or endpoint5 macro for endpoint6/7, would compile but target the wrong register field.
- Masks use `L` suffixes. On usual kernel build targets these constants are fine for 32-bit register fields, but downstream code should still use the established register helper types to avoid sign/width surprises for high-bit masks such as `0x80000000L` and `0xF0000000L`.
- There is no validation logic in this header. Correctness relies on generated consistency between `__SHIFT` and `_MASK` values and on alignment with address definitions elsewhere.

## Unresolved Cross-Chunk References

- Lines before 49571 contain the beginning of `AZF0ENDPOINT4_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_3`; only two masks are visible here.
- Earlier chunks likely contain endpoint0 through endpoint4 full output endpoint definitions and the file prologue/include guard.
- Later chunks contain the remainder of `AZF0INPUTENDPOINT2_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, the rest of input endpoint2 pin controls, and any subsequent input endpoint blocks or file epilogue.
- Address/register offset definitions for these shift/mask macros are not in this slice and must be correlated from sibling register header chunks during final per-file synthesis.
