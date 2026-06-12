# Chunk Research: chunk_feaba26f92a7_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`  
Line range: 64275-66713

## Scope Notes

This chunk is part of the generated AMD DCN 3.0.0 shift/mask header. It contains Azalia/HD Audio register field macros for stream-indirect blocks and endpoint-indirect blocks. The range starts inside the `azf0stream0_streamind` register group, then defines the remaining `AZF0STREAM1` through `AZF0STREAM15` stream field masks, complete `AZF0ENDPOINT0` through `AZF0ENDPOINT2` endpoint field masks, and the beginning of `AZF0ENDPOINT3`.

There are no C functions, structs, enums, inline routines, or executable statements in this chunk. Its API surface is entirely preprocessor constants using the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` convention.

## APIs And Register Field Constants

The stream API surface covers Azalia stream latency and FIFO accounting:

- The chunk begins with the tail of `AZF0STREAM0`, exposing `AZALIA_CUMULATIVE_LATENCY_COUNT` and `AZALIA_CUMULATIVE_REQUEST_COUNT` full-width counter masks at shift 0.
- `AZF0STREAM1` through `AZF0STREAM15` each expose the same five register groups:
  - `AZALIA_FIFO_SIZE_CONTROL`: `MIN_FIFO_SIZE`, `MAX_FIFO_SIZE`, and `MAX_LATENCY_SUPPORT`.
  - `AZALIA_LATENCY_COUNTER_CONTROL`: `AZALIA_LATENCY_COUNTER_RESET`.
  - `AZALIA_WORSTCASE_LATENCY_COUNT`: full 32-bit worst-case count.
  - `AZALIA_CUMULATIVE_LATENCY_COUNT`: full 32-bit cumulative latency count.
  - `AZALIA_CUMULATIVE_REQUEST_COUNT`: full 32-bit cumulative request count.

The endpoint API surface is repeated for `AZF0ENDPOINT0`, `AZF0ENDPOINT1`, and `AZF0ENDPOINT2`, and begins the same pattern for `AZF0ENDPOINT3`:

- Converter capability and control fields:
  - `CODEC_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, with widget type, delay, channel count, format override, power/control capability, stripe, processing, digital, connection-list, unsolicited, and stereo flags.
  - `CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`, covering channel count, bits per sample, sample base/rate, divisor, multiplier, and type.
  - `CODEC_CONVERTER_CONTROL_CHANNEL_STREAM_ID`, including channel ID, stream ID, and converter busy.
  - `CODEC_CONVERTER_CONTROL_DIGITAL_CONVERTER`, including digital enable, validity, validity config, pre-emphasis, copyright, non-audio, professional, level, and category code.
  - Supported stream formats, size/rate capabilities, stripe control, ramp-rate control, GTC embedding, and GTC counter delta/min/max registers.
- Pin capability and control fields:
  - `CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` and `CODEC_PIN_PARAMETER_CAPABILITIES`.
  - Unsolicited response, pin sense, widget control, channel/speaker mapping, and 14 ELD/audio descriptor registers (`AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`).
  - Multichannel enable/mute/channel-ID controls for paired channels, lip-sync response, HBR capability/enable, sink info registers, hot-plug control, forced unsolicited response, configuration default, second multichannel-enable register, and multichannel mode.
  - IEC 60958 channel-status override registers `CODEC_CS_OVERRIDE_0` through `CODEC_CS_OVERRIDE_8` for source number, clock accuracy, word length, sampling frequency, original sampling frequency, CGMS-A, and channel numbers.
  - Association info, digital output status, LPIB snapshot/LPIB/timer snapshot, coding type, format-changed status, wireless display identification, remote keepalive, audio enable status, and audio enabled/disabled/format-changed interrupt statuses.

For `AZF0ENDPOINT3`, this chunk reaches only through the start of `AZF0ENDPOINT3_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_6`; the rest of endpoint3 continues after the requested range.

## Control Flow

There is no runtime control flow. Inclusion of this header makes the macros available to AMDGPU/DC register-access code at compile time. External code is expected to select an Azalia stream or endpoint register from the paired offset header, then use these shift and mask constants to encode, decode, or preserve individual bitfields during register read/modify/write operations.

The visible grouping is generated and linear: comments identify address blocks such as `azf0streamN_streamind` and `azf0endpointN_endpointind`, followed by shift macros and mask macros for each register in that block.

## State And Data Model

The state represented by this chunk is hardware register state:

- Stream registers model per-stream FIFO sizing and latency counters. FIFO size fields are packed into low/middle bytes, while the latency and request counters use full `0xFFFFFFFFL` masks.
- Endpoint registers model HDMI/DP audio codec converter and pin state for each endpoint. The fields include capability advertisements, audio stream format selection, digital converter status, ELD/audio descriptors, sink identity text bytes, hot-plug/audio enable state, LPIB snapshots, and endpoint interrupt status bits.
- Most macros come in paired normalized shift and raw mask forms. Consumers must shift values before applying masks or use helper macros that do that consistently.
- The header itself allocates no storage and mutates no state. Hardware state changes only when external register-access code writes values built with these constants.

## Dependencies

This chunk depends structurally on the rest of `dcn_3_0_0_sh_mask.h` for the opening include guard and the surrounding generated register definitions. It also depends semantically on the paired DCN 3.0.0 offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`, which provides the register addresses or indexed-register selectors corresponding to these shift/mask macros.

Runtime consumers are outside this chunk in the AMDGPU Display Core and audio paths. Those consumers provide the register I/O helpers, indexed-address sequencing, locking, and hardware ordering rules needed to safely read and write the Azalia stream and endpoint registers.

The endpoint blocks are strongly patterned. `AZF0ENDPOINT0`, `AZF0ENDPOINT1`, `AZF0ENDPOINT2`, and the visible part of `AZF0ENDPOINT3` expose equivalent field layouts with only the endpoint number changing. Code that abstracts over endpoints may rely on this generated naming symmetry, but the C preprocessor does not provide type checking for such constructed macro names.

## Risks And Edge Cases

- The requested range starts mid-register group. The first visible line is part of `AZF0STREAM0_AZALIA_WORSTCASE_LATENCY_COUNT`/counter context from the previous chunk, so a complete `AZF0STREAM0` description requires earlier lines.
- The range ends mid-register group. `AZF0ENDPOINT3_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_6` is only partially visible here, and the remainder of endpoint3 fields must be read from the next chunk.
- Many masks use full-width `0xFFFFFFFFL` constants or high-bit masks such as `0x80000000L`. Callers should use unsigned or appropriately sized register values to avoid sign-extension or truncation surprises in intermediate expressions.
- Several capability fields and descriptor bytes are dense packed bitfields. Incorrect shift/mask pairing can silently advertise wrong audio capabilities, sink descriptors, channel mappings, or IEC 60958 channel-status values.
- Stream and endpoint blocks are repetitive but endpoint-specific. Accidentally mixing an `AZF0ENDPOINT1` mask with an `AZF0ENDPOINT2` register address will compile but target the wrong generated namespace assumption.
- The macros describe hardware layout only. They do not encode access permissions, reset values, side effects, or sequencing constraints; those must come from the hardware spec and the calling driver code.
- Because this is a generated ASIC header, hand editing any macro value risks low-level display/audio regressions that are difficult to diagnose from compile-time checks.

## Unresolved Cross-Chunk References

- Earlier lines contain the start of `azf0stream0_streamind`, including `AZF0STREAM0_AZALIA_FIFO_SIZE_CONTROL`, `AZF0STREAM0_AZALIA_LATENCY_COUNTER_CONTROL`, and the beginning of `AZF0STREAM0_AZALIA_WORSTCASE_LATENCY_COUNT`.
- The broader Azalia function/global register definitions before line 64275 provide context for how these stream and endpoint blocks fit into the full audio register map.
- Later lines contain the rest of `AZF0ENDPOINT3`, including the completion of `CODEC_CS_OVERRIDE_6`, `CODEC_CS_OVERRIDE_7/8`, association/status/LPIB/coding/format/wireless/keepalive/audio interrupt fields, and likely additional endpoint blocks.
- Register offset macros for all `AZF0STREAM*` and `AZF0ENDPOINT*` registers are outside this file in the matching DCN 3.0.0 offset header.
- Actual use sites, register I/O helpers, and required hardware sequencing are outside this generated header in AMDGPU/DC implementation files.
