# Chunk Research: chunk_05b7a490b2de_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 2580-4948

## Scope

This chunk is a generated-style AMD DCN 3.1.4 register bitfield mask/shift section for Azalia HDMI/DP audio codec endpoint instances. It contains only C preprocessor `#define` constants and register-name comments; there are no functions, structs, enums, include directives, variables, or executable statements in this range.

The visible slice contains 2,049 `#define` lines: 1,026 mask macros, 1,023 shift macros, and 306 distinct register-name prefixes. The range begins inside the `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_FORMAT_CHANGED` group with mask definitions whose matching shift definitions are before line 2580. It then covers complete `azf0endpoint3_endpointind` through `azf0endpoint6_endpointind` address blocks and begins `azf0endpoint7_endpointind`, ending after only the first `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_UNSOLICITED_RESPONSE__TAG__SHIFT` definition.

## APIs And Macro Surface

The public API exported by this chunk is the AMD register-header bitfield convention:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

Driver code includes this header with companion DCN 3.1.4 register-address headers and uses these constants to decode hardware register values or compose read-modify-write values for Azalia codec endpoint registers. Typical consumers clear a field with `~FIELD_MASK`, encode with `value << FIELD__SHIFT`, and extract with `(reg & FIELD_MASK) >> FIELD__SHIFT`.

The macro namespace is dominated by endpoint-prefixed names:

- `AZF0ENDPOINT2_*` at the beginning of the chunk, limited to the tail of pin format-change, wireless display, remote keepalive, audio enable status, and audio interrupt status fields.
- `AZF0ENDPOINT3_*`, `AZF0ENDPOINT4_*`, `AZF0ENDPOINT5_*`, and `AZF0ENDPOINT6_*`, each exposing the same complete converter, pin, sink-info, channel-status override, LPIB, coding, keepalive, enable, and interrupt-status register fields.
- `AZF0ENDPOINT7_*` at the end of the chunk, covering converter fields and early pin parameter fields before stopping at the start of pin unsolicited-response control.

Major register families repeated per complete endpoint include:

- Converter parameters and controls: audio widget capabilities, converter format, channel/stream ID, digital converter control, stream formats, supported size/rates, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max.
- Pin parameters and controls: pin widget capabilities, pin capabilities, unsolicited response, pin sense, widget control, speaker/channel allocation, audio descriptors 0-13, multichannel enable and enable2, lipsync/HBR responses, sink info 0-8, hot-plug control, forced unsolicited response, default configuration, multichannel mode, association info, output status, LPIB snapshot/LPIB/timer snapshot, coding type, format changed, wireless display identification, and remote keepalive.
- Codec channel-status override registers: `CODEC_CS_OVERRIDE_0` through `CODEC_CS_OVERRIDE_8`, covering IEC channel-status-style byte/bit fields and override enable controls.
- Audio status and interrupt registers: audio enable state, audio-enabled interrupt status, audio-disabled interrupt status, and audio-format-changed interrupt status.

## Control Flow

There is no direct software control flow in this chunk. The macros indirectly support control flow in display/audio driver code that programs or polls the Azalia hardware state machine.

Hardware sequencing implied by the fields includes:

- Converter setup flow: callers configure sample/channel format, channel/stream IDs, digital converter enable/status bits, keepalive, ramp rate, stream formats, and supported rates before or while enabling audio routing.
- Presentation-time/GTC flow: GTC embedding enable, offset-changed, clear-min/max-delta, embedding group, and counter delta/min/max fields support timing capture and synchronization sequences.
- Pin discovery/configuration flow: pin capabilities, widget control, configuration defaults, sink info, audio descriptors, speaker allocation, multichannel controls, coding type, lipsync, HBR, wireless display identification, and keepalive fields describe the HDMI/DP audio sink path that higher-level code must interpret in a coherent order.
- Hotplug and unsolicited-response flow: hot-plug presence, unsolicited tag/enable, forced response, pin sense, format-change reason/response, audio enable/disable flags, masks, and interrupt type fields imply interrupt service routines that acknowledge or mask hardware events.
- LPIB flow: snapshot-control, snapshot data, and timer snapshot fields support audio playback position capture. Consumers must coordinate snapshot request/enable bits with readback registers.

## State Modeled By The Macros

The chunk models hardware register state rather than software-owned data structures.

Important state categories include:

- Audio format state: number of channels, bits per sample, sample base divisor/multiple/rate, stream type, channel ID, stream ID, coding type, stream format support, audio rate capability, and audio bit capability.
- Digital converter state: digital enable, validity, validity configuration, pre-emphasis/copyright/non-audio/professional/level bits, channel-status category/code fields, and keepalive.
- Endpoint capability state: converter and pin audio-widget capabilities, pin impedance/jack/headphone/output/input/balanced I/O/HDMI/DP/VREF/EAPD capabilities, stripe capability, and power/control support flags.
- Sink and descriptor state: audio descriptor SAD fields such as coding type, channel count, supported rates, supported sample sizes, max bitrate, profile, byte indexes, speaker allocation, sink manufacturer/product identifiers, port IDs, connection info, and sink description bytes.
- Multichannel state: per-channel speaker mappings for channels 0-7, mute/enable bits for channels 0-7, channel count, channel enable, multichannel mode, and enable2 variants.
- Hotplug and event state: presence detect, unsolicited response tag and enable, forced codec response, pin sense, audio enabled/disabled/format-changed flags, interrupt masks, interrupt types, and audio enable status.
- Channel-status override state: consumer/professional, copyright, additional format info, category code, source/channel numbers, sampling frequency, clock accuracy, word length, original sampling frequency, validity, and per-byte override enables.
- Playback-position/timing state: LPIB snapshot controls, LPIB value, LPIB timer snapshot, presentation-time embedding group, GTC counter delta, and min/max observed delta.

## Dependencies

This chunk is meaningful only with surrounding generated AMD display headers and the AMDGPU/DC display register access infrastructure:

- Register offset/address macros for these field names are not in this chunk; they live in companion DCN 3.1.4 register offset headers.
- Callers depend on AMDGPU register read/write helpers and generated macro utilities elsewhere in the driver tree to apply these masks and shifts to MMIO values.
- Adjacent chunks are needed for complete boundary register records. The `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_FORMAT_CHANGED` shift definitions precede line 2580, and most of `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_UNSOLICITED_RESPONSE` follows after line 4948.
- Semantic encodings are not defined here. Values for audio coding types, channel allocations, sink-info byte meanings, stream formats, rate/bit capabilities, response reasons, interrupt types, and channel-status codes require hardware documentation or consuming driver code.
- Sibling ASIC-version headers may expose similar endpoint macro names with generation-specific masks and field availability. Code must include the header matching the target DCN 3.1.4 ASIC.

## Risks And Invariants

- Manual edits are high risk. A wrong mask or shift can silently corrupt audio endpoint programming, causing absent HDMI/DP audio, bad sample format selection, wrong channel mapping, broken sink capability reporting, missed audio interrupts, or invalid channel-status packets.
- The endpoint blocks are intentionally repetitive. Endpoint 3 through endpoint 6 should remain structurally aligned, and endpoint 7 is expected to continue the same pattern after this chunk.
- Boundary splits are significant. This range is not a complete semantic unit because it begins mid-register group and ends after only one field definition from the endpoint7 unsolicited-response group.
- Several generated names intentionally contain repeated words such as `*_MASK_MASK` for fields named `MASK`. These are part of the API and should not be normalized.
- Full-width masks such as `0xFFFFFFFFL` and high-position fields should be handled as unsigned register values to avoid signedness-sensitive behavior in downstream C code.
- Field widths do not validate inputs. Consumers must range-check or mask values before shifting into fields for sample formats, channel indexes, descriptor bytes, sink info bytes, GTC deltas, LPIB values, and interrupt masks.
- Status, mask, acknowledge, and force fields may have side effects when written. This header does not encode read-only/write-one-to-clear/write-one-to-set behavior, so usage must follow hardware documentation and existing driver conventions.

## Unresolved Cross-Chunk References

- Lines before 2580 contain the missing shift definitions and earlier fields for `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_FORMAT_CHANGED`; this chunk only sees its masks.
- Lines after 4948 continue `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_UNSOLICITED_RESPONSE` with the missing mask definitions and likely the rest of endpoint7 pin/audio status surface.
- Earlier endpoint0-endpoint2 definitions and later endpoint7-plus definitions are outside this range; cross-endpoint consistency must be validated with those neighboring chunks.
- Register offsets, address block base mappings, and endpoint instancing rules are outside this mask/shift slice.
- Higher-level AMDGPU/DC code that consumes these constants for Azalia endpoint initialization, ELD/sink capability handling, HDMI/DP audio format programming, hotplug/unsolicited-response handling, GTC/LPIB timing, and interrupt handling is outside this source range.
- Hardware reset defaults, legal enum values, write ordering, and side-effect rules for the represented registers are not visible in this generated header chunk.
