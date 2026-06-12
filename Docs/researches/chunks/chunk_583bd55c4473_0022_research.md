# Chunk Research: chunk_583bd55c4473_0022

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 52235-54345

## Scope

This chunk is the tail of a generated AMD DCN 1.0 register shift/mask header. It contains only preprocessor constants: no functions, structs, executable statements, or runtime branches. The public surface is the macro namespace exported to C code that programs or decodes DCN Azalia audio codec registers.

The first visible line is the final mask macro for `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_LPIB_TIMER_SNAPSHOT`, so the chunk starts in the middle of the preceding `AZF0ENDPOINT7` output/pin endpoint section. It then defines the remaining `AZF0ENDPOINT7` audio status macros, all `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7` input endpoint mask/shift macros, and ends the include guard with `#endif`.

## APIs and Macro Surface

The API provided by this chunk is a large set of `#define` constants following the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The visible `AZF0ENDPOINT7` tail covers:

- `CODEC_PIN_CONTROL_CODING_TYPE`: `CODING_TYPE`.
- `CODEC_PIN_CONTROL_FORMAT_CHANGED`: format change flag, ack/UR enable, reason, and response.
- `CODEC_PIN_CONTROL_WIRELESS_DISPLAY_IDENTIFICATION`: wireless display identification field.
- `CODEC_PIN_CONTROL_REMOTE_KEEPALIVE`: keepalive enable and capability.
- `AUDIO_ENABLE_STATUS`: audio enable status.
- `AUDIO_ENABLED_INT_STATUS`, `AUDIO_DISABLED_INT_STATUS`, `AUDIO_FORMAT_CHANGED_INT_STATUS`: flag, mask, and type fields for audio enable/disable/format-change interrupts.

The primary body repeats the same register families for each input endpoint block:

- Address blocks: `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint7_inputendpointind`.
- Converter parameter/control registers:
  - `CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`
  - `CODEC_INPUT_CONVERTER_CONTROL_CONVERTER_FORMAT`
  - `CODEC_INPUT_CONVERTER_CONTROL_CHANNEL_STREAM_ID`
  - `CODEC_INPUT_CONVERTER_CONTROL_DIGITAL_CONVERTER`
  - `CODEC_INPUT_CONVERTER_PARAMETER_STREAM_FORMATS`
  - `CODEC_INPUT_CONVERTER_PARAMETER_SUPPORTED_SIZE_RATES`
- Input pin parameter/control registers:
  - `CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`
  - `CODEC_INPUT_PIN_PARAMETER_CAPABILITIES`
  - `CODEC_INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE`
  - `CODEC_INPUT_PIN_CONTROL_RESPONSE_INPUT_PIN_SENSE`
  - `CODEC_INPUT_PIN_CONTROL_WIDGET_CONTROL`
  - `CODEC_INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE`
  - `CODEC_INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE2`
  - `CODEC_INPUT_PIN_CONTROL_RESPONSE_HBR`
  - `CODEC_INPUT_PIN_CONTROL_CHANNEL_ALLOCATION`
  - `CODEC_INPUT_PIN_CONTROL_HOT_PLUG_CONTROL`
  - `CODEC_INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE_FORCE`
  - `CODEC_INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT`
  - `CODEC_INPUT_PIN_CONTROL_LPIB_SNAPSHOT_CONTROL`
  - `CODEC_INPUT_PIN_CONTROL_LPIB`
  - `CODEC_INPUT_PIN_CONTROL_LPIB_TIMER_SNAPSHOT`
  - `CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL`
  - `CODEC_INPUT_PIN_CONTROL_INFOFRAME`

Representative fields include audio widget capability bits (`DIGITAL`, `POWER_CONTROL`, `CONNECTION_LIST`, `TYPE`), converter format fields (`NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, sample base rate/multiple/divisor, `STREAM_TYPE`), digital converter status bits (`DIGEN`, validity/configuration flags, copy/non-audio/professional flags, category code, keepalive), pin capabilities (`HDMI`, `DP`, jack/presence/impedance capabilities), per-channel multichannel enable/mute/channel-id fields for channels 0-7, hot-plug/audio-enabled status, unsolicited response forcing, configuration-default topology fields, LPIB snapshot values, input activity/status, and HDMI/DP audio infoframe fields.

## Control Flow

There is no runtime control flow. The only structural flow is textual generation order:

1. Finish the visible tail of `AZF0ENDPOINT7` pin/audio status definitions.
2. Emit eight nearly identical `AZF0INPUTENDPOINT<n>` address-block sections.
3. Close the header guard with `#endif` at line 54345.

Any behavioral meaning comes from downstream register accessor code that combines these masks and shifts with MMIO reads/writes. This chunk itself performs no reads, writes, validation, or dispatch.

## State and Data Model

The state model is hardware register state encoded as bitfields. The macros define bit positions and masks for 32-bit register values. The chunk does not store state, but it documents how callers can extract or set state in:

- Audio stream format and stream/channel IDs.
- Digital converter enable/status and keepalive fields.
- Input pin presence, impedance, widget enablement, and hot-plug/audio-enable state.
- Multichannel routing state for channel slots 0-7.
- LPIB position/timer snapshots and cyclic-buffer wrap count.
- Input activity and channel-layout infoframe status.

Most fields use one-bit masks, small contiguous nibble/byte masks, or full-register masks such as `0xFFFFFFFFL` for `STREAM_FORMATS`, `LPIB`, and `LPIB_TIMER_SNAPSHOT`.

## Dependencies

This header depends on the surrounding generated DCN register ecosystem:

- The corresponding address/offset header is needed to map each register name to an MMIO or indexed-register address. This file only provides shift and mask values.
- Downstream AMD DRM/DCN audio code must use matching register names and field names. These macros are not useful without the register access helpers that apply masks and shifts.
- The include guard opened earlier in the file is closed by this chunk's final `#endif`; this chunk therefore depends on prior chunks for the guard start and earlier register definitions.
- The macro naming implies DCN 1.0 Azalia audio codec hardware semantics; consumers must not mix these masks with a different ASIC generation unless the generated register contract is known to match.

## Risks

- Because this is generated, manual edits are high risk. A single wrong shift or mask silently corrupts hardware register programming or decoding.
- The sections for input endpoints 0-7 are intentionally repetitive. Copy/paste or generation drift between endpoint instances would be hard to notice in review and could affect only one connector/input path.
- Some masks use the `L` suffix and include high-bit values such as `0x80000000L` and `0xF0000000L`. Downstream code should use unsigned-width-aware operations to avoid sign-extension surprises on platforms where `long` width or signed promotion matters.
- The chunk boundary starts mid-register group at line 52235. Any report or tool that treats this chunk as self-contained would miss the corresponding `LPIB_TIMER_SNAPSHOT__SHIFT` line and earlier `AZF0ENDPOINT7` context.
- The header ends at line 54345. Appending additional generated macros after this line would require moving the include-guard close.

## Unresolved Cross-Chunk References

- The beginning of the `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_LPIB_TIMER_SNAPSHOT` group is in the previous chunk; only its mask line is visible here.
- The include guard name and all earlier global/common register sections are outside this chunk.
- The address definitions for every register named here are outside this file or in earlier/later generated headers, so this chunk cannot identify concrete register offsets.
- Runtime users of these masks are not visible in this slice. Cross-reference with AMD DCN Azalia audio programming code is needed to determine which fields are read-only status, writeable control, write-one-to-clear interrupt flags, or hardware-latched snapshots.
