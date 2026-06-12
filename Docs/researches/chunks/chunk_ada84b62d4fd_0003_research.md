# Chunk Research: chunk_ada84b62d4fd_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 4949-7220

## Scope

This chunk is a generated-style slice of the DCN 3.1.4 register shift/mask header. It contains preprocessor constants only: field `__SHIFT` values and field `_MASK` values for Azalia F0 audio endpoint register fields. There are no functions, structs, enums, storage definitions, inline helpers, conditionals, or executable statements in this range.

The visible range contains 2,025 `#define` lines, 231 comment lines, and 8 `addressBlock` comments. It begins in the middle of the `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_UNSOLICITED_RESPONSE` field group and ends exactly after `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_SUPPORTED_SIZE_RATES`. The next input endpoint 7 pin-parameter group begins on line 7221, outside this chunk.

## APIs And Data Defined

The exported API surface is a macro namespace of hardware field metadata. Consumers combine a register value with these constants to extract or update bitfields, typically through AMDGPU/DCN register helper macros that expect `<register>__<field>__SHIFT` and `<register>__<field>_MASK` names.

Major visible macro families:

- Tail of output `AZF0ENDPOINT7` pin control, including unsolicited response enable/tag, pin sense, widget output enable, speaker/channel allocation, audio descriptors 0-13, multichannel enables, lipsync, HBR, sink info, hot-plug control, forced unsolicited response, configuration default, codec status overrides, LPIB snapshots, coding type, format-change reporting, wireless display identification, remote keepalive, and audio enable/disable/format-change interrupt status.
- Input endpoint address blocks `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint6_inputendpointind`, each with a repeated group layout for input converter and input pin controls.
- Start of input endpoint address block `azf0inputendpoint7_inputendpointind`, covering converter audio widget capabilities, converter format, channel/stream ID, digital converter control, stream formats, and supported size/rates.

The repeated input endpoint groups expose fields for:

- Converter audio widget capabilities: audio channel capability, input/output amplifier presence, override capability, format override, stripe, processing widget, unsolicited-response capability, connection list, digital, power control, left/right swap, delay, and type.
- Converter format: channel count, bits per sample, sample base divisor/multiple/rate, and stream type.
- Converter stream routing and digital control: channel ID, stream ID, digital enable, validity/configuration/preemphasis/copy/non-audio/professional bits, category code, and keepalive.
- Stream capability registers: full `STREAM_FORMATS` masks plus supported audio rate and bit capabilities.
- Input pin audio widget and pin capabilities: amplifier/processing/digital/power properties, impedance sense, trigger, jack detect, output/input capability, balanced pins, HDMI/DP capability, VREF, and EAPD.
- Input pin control/status: unsolicited response tag/enable, input pin sense presence/eldvalid, widget input enable, multichannel enable/mute/channel ID groups, HBR capability/enable, channel allocation, hot-plug audio enable/clock gating, forced unsolicited response, configuration default, LPIB snapshot/timer state, input activity/status-control interrupt enables, and HDMI/DP-style infoframe fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map ordering:

1. Complete most of output endpoint 7 pin-control field metadata after a field group started in the previous chunk.
2. Emit complete input endpoint blocks 0 through 6 with identical field layouts and endpoint-specific macro prefixes.
3. Start input endpoint block 7 and emit its converter-side metadata through supported size/rate fields.

Runtime sequencing, polling, locking, read-modify-write behavior, interrupt handling, and endpoint selection are all implemented by code that includes this header. This chunk only supplies numeric constants for bit placement.

## State And Data Effects

This chunk has no direct state effects. It does not read or write registers by itself, allocate memory, mutate driver state, or interact with hardware.

The constants indirectly affect hardware programming wherever consumer code uses them against Azalia F0 codec registers. Incorrect values would cause consumers to read or modify the wrong bits within a 32-bit register value. The most relevant state surfaces represented here are:

- Audio endpoint capability reporting, including HDMI/DP capability bits and supported sample rates/bit depths.
- Audio stream format and channel/stream routing for input converter endpoints.
- Digital converter state such as digital enable, category code, non-audio/professional flags, and keepalive.
- Pin control state, including unsolicited response enables, hot-plug audio enable, widget input/output enable, HBR enablement, channel allocation, configuration defaults, infoframe validity, and LPIB snapshots.
- Interrupt/status metadata for audio enabled, disabled, format changed, and input-activity/infoframe-change events.

## Dependencies

Visible and inferred dependencies:

- This file is the shift/mask partner for DCN 3.1.4 register offset headers in the same generated ASIC register tree. Consumers need both the address/offset macro and these field macros to perform correct register access.
- AMDGPU display and audio code likely accesses these constants through register helper macros that build field masks from the generated naming convention rather than through typed APIs.
- The chunk relies on C preprocessor global macro semantics. Once included, every macro in this range enters the including translation unit's macro namespace.
- Hardware register documentation or AMD's register database is the authoritative source for these bit positions. Local source inspection can verify structure and consistency but not silicon truth.
- The repeated endpoint blocks imply a dependency on instance selection elsewhere: code must choose endpoint 0-7 consistently with the register address being accessed.

## Risks And Invariants

- Boundary risk: line 4949 starts with `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_UNSOLICITED_RESPONSE__ENABLE__SHIFT`; the same register's comment and `TAG__SHIFT` macro are on lines 4947-4948 in the previous chunk.
- Boundary risk: line 7220 ends after endpoint 7 converter supported size/rates. The next field group, `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, begins on line 7221 in the following chunk.
- Every field generally appears as a shift/mask pair. A missing or mismatched pair would break common read/write-field helper assumptions.
- The input endpoint blocks 0-6 are intentionally repetitive. Generation or copy errors are hard to spot because most identifiers differ only by endpoint number.
- The output endpoint 7 section has a different shape from the input endpoint sections. Consumers must not mix `AZF0ENDPOINT7_*` output-pin macros with `AZF0INPUTENDPOINT7_*` input-pin/converter macros.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` depend on consumers treating the register value as a 32-bit quantity. Signed intermediate types or unguarded shifts could create subtle bugs outside this header.
- Some registers expose status or interrupt fields while others expose writable controls. This header does not encode access type, write-one-to-clear behavior, reserved bits, or ordering constraints.
- All names are global preprocessor symbols. Including incompatible ASIC-family shift/mask headers in one translation unit can produce redefinition hazards or accidental use of the wrong family's constants.

## Unresolved Cross-Chunk References

- Previous chunk `chunk_05b7a490b2de_0002` contains the start of `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_UNSOLICITED_RESPONSE` and earlier endpoint 7 pin-capability fields.
- Next chunk `chunk_8fdbeccc6807_0004` contains the continuation of `azf0inputendpoint7_inputendpointind`, beginning with endpoint 7 input pin audio widget capability fields and likely the remaining endpoint 7 input pin controls.
- File-level include guard, license/header context, preceding Azalia output endpoint blocks, later input endpoint/register families, and the final `#endif` are outside this chunk.
- Register address macros are not present here; they must be resolved from the matching DCN 3.1.4 offset header or other generated register-address metadata.
- Actual users, access sequencing, interrupt handling, and hardware side effects must be resolved in AMDGPU display/audio consumer code and hardware documentation.
