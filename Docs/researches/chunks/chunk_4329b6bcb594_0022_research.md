# Chunk Research: chunk_4329b6bcb594_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 52103-54473

## Scope

This chunk is a generated bitfield mask/shift slice for DCN 3.2.1 Azalia/HDA audio endpoint registers. It contains C preprocessor constants only: `#define` entries for field shifts and field masks, plus `//` register-block comments used as generated structure markers.

The visible range starts in the middle of the `AZF0ENDPOINT3` pin-control multichannel-enable block, covers the end of endpoint 3, covers full generated address blocks for `azf0endpoint4_endpointind`, `azf0endpoint5_endpointind`, and `azf0endpoint6_endpointind`, and then covers most of `azf0endpoint7_endpointind` up through `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_ASSOCIATION_INFO`. The requested stop line cuts endpoint 7 before its trailing digital-output, LPIB, coding-type, remote-keepalive, and interrupt-status blocks.

The chunk has 2,049 `#define` lines and 314 comment lines in the requested 2,371-line range. Macro count by visible endpoint prefix is:

- `AZF0ENDPOINT3`: 215 defines, because the endpoint block began before this chunk.
- `AZF0ENDPOINT4`: 470 defines.
- `AZF0ENDPOINT5`: 470 defines.
- `AZF0ENDPOINT6`: 470 defines.
- `AZF0ENDPOINT7`: 424 defines, because the endpoint block continues after this chunk.

## APIs And Data Defined

The API surface is compile-time constants named:

- `AZF0ENDPOINT<n>_<REGISTER>__<FIELD>__SHIFT`
- `AZF0ENDPOINT<n>_<REGISTER>__<FIELD>_MASK`

These constants are intended to be paired with matching register offset macros from the DCN 3.2.1 offset header and with AMD display register access/update helpers that use field masks and shifts to pack or extract hardware register fields.

For complete endpoint blocks visible here, the generated register families are highly regular:

- Converter capability and control fields:
  - `CODEC_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` exposes widget metadata such as channel count, power/control/presence-detect capabilities, widget type, delay, connection-list support, and CP capability.
  - `CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT` defines stream format fields for channel count, bits per sample, sample base rate, multiplier, divisor, and type.
  - `CODEC_CONVERTER_CONTROL_CHANNEL_STREAM_ID` defines channel and stream identifiers.
  - `CODEC_CONVERTER_CONTROL_DIGITAL_CONVERTER` defines digital-converter state, validity, validity config, emphasis, copyright, non-audio, professional, level, and category code bits.
  - `CODEC_CONVERTER_PARAMETER_STREAM_FORMATS`, `SUPPORTED_SIZE_RATES`, `STRIPE_CONTROL`, `RAMP_RATE`, `GTC_EMBEDDING`, and `GTC_COUNTER_DELTA*` expose supported formats, sample sizes/rates, HDMI/DP audio striping, ramping, global-time-counter embedding, and timing-delta fields.
- Pin capability and control fields:
  - `CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` and `CODEC_PIN_PARAMETER_CAPABILITIES` describe pin widget metadata and digital/HDMI/DP/EAPD/impedance/presence-detect behavior.
  - `CODEC_PIN_CONTROL_UNSOLICITED_RESPONSE`, `RESPONSE_PIN_SENSE`, `WIDGET_CONTROL`, and `CHANNEL_SPEAKER` expose unsolicited-response enable/tag, pin sense/presence/ELD-valid state, widget output enable, and per-speaker allocation bits.
  - `CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13` define EDID-like audio descriptor fields such as max channels, supported frequencies, descriptor byte payloads, sample sizes, and maximum bit rate.
  - `CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` and `MULTICHANNEL_ENABLE2` define per-pair and odd-channel enable/mute/channel-id fields for channels 0-7.
  - `CODEC_PIN_CONTROL_MULTICHANNEL_MODE` exposes the mode selector for multichannel routing.
  - `CODEC_PIN_CONTROL_RESPONSE_LIPSYNC`, `RESPONSE_HBR`, `SINK_INFO0` through `SINK_INFO8`, `HOT_PLUG_CONTROL`, `UNSOLICITED_RESPONSE_FORCE`, and `RESPONSE_CONFIGURATION_DEFAULT` define lip-sync values, high-bit-rate audio capability/enable, sink manufacturer/product/description/port-id fields, hot-plug/audio-enabled state, forced unsolicited response payloads, and default HDA pin configuration fields.
- IEC 60958 channel-status override fields:
  - `PIN_CONTROL_CODEC_CS_OVERRIDE_0` through `_8` define source mode/number, clock accuracy, word length, sampling frequency, original sampling frequency, sampling frequency coefficient, MPEG surround, CGMS-A, validity, and channel-number fields.
- Runtime/status fields:
  - `CODEC_PIN_ASSOCIATION_INFO` carries a full-width association-info value.
  - For endpoint 3 and complete endpoints 4-6, the chunk also includes `DIGITAL_OUTPUT_STATUS`, `LPIB_SNAPSHOT_CONTROL`, `LPIB`, `LPIB_TIMER_SNAPSHOT`, `CODING_TYPE`, `FORMAT_CHANGED`, `WIRELESS_DISPLAY_IDENTIFICATION`, `REMOTE_KEEPALIVE`, `AUDIO_ENABLE_STATUS`, and audio enabled/disabled/format-changed interrupt status fields.

Notable field layouts repeated across endpoints include:

- Single-bit booleans generally have masks like `0x00000001L`, `0x00000002L`, or other one-bit positions.
- Packed 4-bit channel identifiers use nibble masks such as `0x000000F0L`, `0x0000F000L`, `0x00F00000L`, and `0xF0000000L`.
- Sink description bytes are packed four per register in `SINK_INFO4` through `SINK_INFO7`, with `SINK_INFO8` carrying bytes 16 and 17.
- Full-register payload fields use `0xFFFFFFFFL`, for example port IDs, LPIB values, timer snapshots, GTC deltas, wireless-display identification, remote keepalive payloads, and association info.

## Control Flow

There is no executable control flow in this chunk. The header contributes constants that later code uses during compile-time macro expansion and runtime MMIO field programming.

The typical consuming flow is:

1. DCN 3.2.1 display/audio code includes the matching offset and mask headers.
2. Register-table macros paste a symbolic register and field name into the generated macro names.
3. Read/modify/write helpers use the `*_MASK` and `*__SHIFT` values to isolate, clear, pack, or decode fields in a 32-bit register value.
4. Those packed values are written through MMIO to configure HDA/Azalia converter and pin widgets for display audio endpoints.

The chunk therefore affects runtime behavior indirectly. Incorrect shifts or masks can cause later audio programming to set or read the wrong bits even when the register offset itself is correct.

## State And Data Effects

The chunk itself has no mutable state, no functions, and no direct hardware side effects. Its constants describe bit layout for hardware state managed elsewhere.

Hardware state represented by these definitions includes:

- Display-audio converter format, stream/channel assignment, digital converter metadata, supported stream formats, sample sizes, sample rates, and timing/GTC fields.
- Pin widget capabilities, unsolicited-response behavior, pin sense, ELD/presence status, channel/speaker allocation, audio descriptors, HBR support, lip-sync data, sink identity/description, and hot-plug/audio-enabled state.
- Multichannel enable, mute, channel-id, and mode state for channels 0-7.
- IEC 60958 channel-status override state, including sampling frequency, word length, channel numbers, CGMS-A, MPEG surround, and related override-enable bits.
- Runtime progress/status fields such as LPIB snapshot, LPIB timer snapshot, coding type, format-change state, remote keepalive, wireless-display identification, audio enable status, and endpoint audio interrupts.

Because the constants are generated preprocessor API, their "state" is the source-level contract between the ASIC register database and display/audio code. Numeric stability and exact macro spelling are the primary invariants.

## Dependencies

- This header depends conceptually on the matching DCN 3.2.1 offset header for register addresses. This file only defines field positions and masks, not register offsets.
- Consumers depend on AMD display register access helpers and token-pasting macros that combine register names with `__FIELD__SHIFT` and `FIELD_MASK` definitions.
- The surrounding generated header supplies other endpoint blocks and the include guard; this range is not a complete standalone C header.
- Adjacent generated ASIC versions and nearby endpoint instances are useful comparison points, but this DCN 3.2.1 file is the contract for this ASIC's field layout.
- The field semantics correspond to HDA/Azalia and HDMI/DP display audio concepts such as converter widgets, pin widgets, ELD/sink info, IEC 60958 channel status, HBR, and LPIB.

## Risks And Invariants

- The main invariant is exact generated bit layout. A single wrong mask or shift can silently corrupt unrelated fields in the same 32-bit register.
- Mask and shift pairs must agree. For example a field shifted by `0x4` should use a mask covering the intended bits at that position, not the unshifted low bits.
- Endpoint blocks are intentionally repetitive. Endpoint 4, 5, and 6 are complete and have the same generated shape and define count in this chunk; endpoint 3 and 7 are partial because of chunk boundaries. A local diff that treats those partial counts as semantic differences would be misleading.
- Token-pasting consumers require exact names, including endpoint number, register component order, double-underscore field separator, and `__SHIFT`/`_MASK` suffixes.
- The `L` suffix on masks is part of the generated style used throughout the header. Changing literal type/format could affect warning behavior or macro comparisons in consumers.
- Full-width masks such as `0xFFFFFFFFL` must be handled carefully on platforms where plain `long` width differs; existing generated code consistently uses this style, so local changes should not "fix" it in isolation.
- Many fields are single bits next to multi-bit fields in the same register, such as digital converter state and hot-plug control. Read/modify/write helpers must preserve unrelated bits when updating one field.
- Status and interrupt fields are represented the same way as control fields. Consumers need external knowledge of read-only, write-one-to-clear, sticky, or latched behavior; it is not encoded in these macros.
- The chunk is generated data. Manual edits risk diverging from the ASIC register source database and from sibling offset/mask headers.

## Unresolved Cross-Chunk References

- Lines before 52103 contain the start of the `AZF0ENDPOINT3_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` block and earlier endpoint 3 converter/pin/audio-descriptor fields. This chunk begins at the `MULTICHANNEL45_MUTE` field, so endpoint 3 cannot be validated as complete from this range alone.
- Lines after 54473 contain the rest of endpoint 7 after `CODEC_PIN_ASSOCIATION_INFO`, including blocks visible for endpoints 3-6 such as `DIGITAL_OUTPUT_STATUS`, LPIB snapshot/value/timer, coding type, format changed, wireless display identification, remote keepalive, audio enable status, and audio interrupt status.
- The matching register offset macros for these fields are outside this chunk, so this report cannot confirm absolute MMIO addresses or endpoint instance offset strides.
- The generated source database or script that produced this header is not visible here; field meanings, access permissions, reset values, and write semantics must be confirmed against external register documentation or neighboring generated artifacts.
- Runtime users of these exact endpoint macros are outside this chunk. Cross-referencing display audio setup code is needed to identify which endpoint instances and fields are actively programmed on DCN 3.2.1 hardware.
