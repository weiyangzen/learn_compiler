# Chunk Research: chunk_833f0cc0d541_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 54356-56859

## Scope

This chunk is a generated-style slice of the AMD DCN 3.6.0 register shift/mask header. It is data-only C preprocessor content: no functions, structs, enums, storage definitions, includes, conditionals, branches, loops, or executable statements are present.

The range starts in the middle of `AZALIA_F2_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, after that register's shift definitions and first two mask definitions. It covers generic Azalia F2 codec descriptor/sink-info/input/root groups, CRC result groups, stream latency groups for streams 0-15, complete output endpoint 0 and endpoint 1 field layouts, and the beginning of output endpoint 2. The range ends inside `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO4` after only `DESCRIPTION0__SHIFT`; the remaining shifts and masks for that register continue after this chunk.

The visible range contains 2,038 `#define` lines: 1,014 `__SHIFT` definitions and 1,024 `_MASK` definitions. The ten-extra-mask imbalance is explained by the chunk boundaries: eleven mask definitions for the opening audio-widget-capabilities register have matching shifts before line 54356, while the final `SINK_INFO4__DESCRIPTION0__SHIFT` has its matching mask after line 56859.

## APIs And Data Defined

The exported API is the macro namespace consumed by AMDGPU/DCN register helpers:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset of a field inside a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: pre-shifted mask for that field.

Visible macro families include:

- Generic Azalia F2 pin/audio descriptor fields: tail masks for `AZALIA_F2_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, full `AZALIA_F2_CODEC_PIN_PARAMETER_CAPABILITIES`, `CONNECTION_LIST_LENGTH`, and `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`.
- Generic sink-info fields: manufacturer ID, product ID, sink-description length, two 32-bit port ID values, and `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17` byte-packed description registers.
- Controller CRC result fields: `AZALIA_INPUT_CRC0_CHANNEL0..7`, `AZALIA_INPUT_CRC1_CHANNEL0..7`, `AZALIA_CRC0_CHANNEL0..7`, and `AZALIA_CRC1_CHANNEL0..7`, each exposing full-width CRC values.
- Input F2 codec fields: input converter format, channel/stream ID, digital converter status/control bits, input converter capabilities, supported size/rates, stream formats, input pin widget/unsolicited/pin-sense/default-configuration fields, multichannel enables, HBR, LPIB snapshots, input status control, infoframe, channel status, and input pin capabilities.
- Root/function F2 codec fields: vendor/device ID, revision ID, subordinate node count, power state, subsystem ID response words, converter synchronization, function reset, group type, supported rates/formats, and supported power states.
- Stream instance fields for `AZF0STREAM0` through `AZF0STREAM15`: FIFO size, latency counter enable/clear/status, worst-case latency, cumulative latency, and cumulative request counters.
- Output endpoint 0 and endpoint 1 complete visible layouts: converter widget capabilities, converter format, channel/stream ID, digital converter fields, stream formats, supported size/rates, stripe control, ramp-rate control, GTC embedding and counter deltas, pin widget and pin capabilities, unsolicited response, pin sense, widget output enable, speaker/channel allocation, ACP data, audio descriptors 0-13, multichannel enable registers, lipsync, HBR, sink info, hot-plug control, forced unsolicited response, default configuration, multichannel mode, IEC 60958 channel-status override registers, association info, digital output status, LPIB snapshots, coding type, format-changed status, wireless display identification, remote keepalive, audio enable/disable/format-change interrupt status, and endpoint fine-grain clock-gating repeat disable.
- Output endpoint 2 partial layout: converter and pin fields through `SINK_INFO3`, plus only the first shift macro for `SINK_INFO4`.

## Control Flow

There is no runtime control flow in this chunk. The ordering is generated register-map order:

1. Finish generic F2 pin capability metadata and endpoint descriptor/sink-info indirect blocks.
2. Define Azalia controller CRC result windows.
3. Define F2 input codec and F2 root/function codec field layouts.
4. Define repeated stream telemetry blocks for streams 0-15.
5. Define repeated output endpoint layouts for endpoint 0, endpoint 1, and the visible beginning of endpoint 2.
6. Stop inside endpoint 2 sink-description byte packing.

Runtime sequencing is implemented by consumers that include this header, pair these field constants with register indices from the matching offset header, and perform MMIO or indexed endpoint register reads and writes.

## State And Data Effects

This chunk has no direct side effects. It does not read or write hardware, allocate memory, mutate driver state, or take locks.

When used by display/audio driver code, these constants describe hardware state such as audio converter format, stream/channel IDs, HDMI/DP pin capabilities, unsolicited response behavior, pin sense, speaker allocation, audio descriptor payloads, sink manufacturer/product/description data, LPIB snapshots, CRC results, latency counters, GTC timestamps, format-change status, keepalive, and audio enable/disable interrupt status.

Several fields are full 32-bit values (`0xFFFFFFFFL`), including CRC channels, LPIB values, timer snapshots, GTC deltas, port IDs, stream formats, and latency counters. Many others are byte-, nibble-, or single-bit fields packed into shared registers. Consumer code must preserve unrelated bits during read-modify-write operations and must know from hardware docs or driver logic whether status fields are read-only, sticky, self-clearing, or write-one-to-clear.

## Dependencies

- The matching register/index header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`. Examples visible there include `ixAZALIA_F2_CODEC_INPUT_CONVERTER_CONTROL_CONVERTER_FORMAT`, `ixAZF0STREAM15_AZALIA_FIFO_SIZE_CONTROL`, and `ixAZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO4`.
- AMDGPU display register helpers and generated register tables depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming convention.
- Azalia endpoint access depends on the surrounding indirect endpoint/controller register model: this header supplies field layout only, not endpoint selection, indexed access mechanics, valid values, or programming order.
- Semantic details such as reset values, access permissions, interrupt clear behavior, legal stream formats, and valid HDMI/DP audio descriptor encodings are external to this macro-only header.

## Risks And Invariants

- Generated-header fidelity is the main invariant. A wrong bit number, mask width, endpoint prefix, stream number, or field suffix can compile successfully while causing incorrect hardware programming.
- Shift/mask pairing must be preserved across chunk boundaries. The local shift/mask count mismatch is expected from the opening and closing split registers, but internal unpaired definitions would be a register database or generation defect.
- Endpoint layouts are highly repetitive. Endpoint 0 and endpoint 1 are complete in this range; endpoint 2 is partial and must not be treated as complete by a chunk-local audit.
- Similar names across generic `AZALIA_F2_*`, `AZF0ENDPOINTN_*`, `AZF0STREAMN_*`, and `AZALIA_INPUT_CRC*` groups are not interchangeable. Consumers must pair field macros with the matching register index from the offset header.
- High-bit masks such as `0x80000000L` and full-width masks rely on 32-bit register semantics. Callers should avoid signedness surprises in wider C expressions.
- The macros do not encode hardware access type or ordering constraints. Interrupt/status fields, hot-plug controls, LPIB snapshot locks, GTC embedding, and clock-gating repeat-disable bits need consumer-side sequencing and polling rules.

## Unresolved Cross-Chunk References

- Lines before 54356 contain the comment, all shift definitions, and first two mask definitions for `AZALIA_F2_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`.
- Lines after 56859 contain the remaining `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO4` fields, later endpoint 2 sink-info/tail fields, and likely subsequent endpoint instances.
- File-level license text, include guard, earlier generated register families, later generated register families, and closing preprocessor directives are outside this range.
- `dcn_3_6_0_offset.h` is required to map these field constants to actual register indices and address spaces.
- Driver code outside this slice is required to determine endpoint selection, locking, register programming order, valid field values, polling, and interrupt clear behavior.
