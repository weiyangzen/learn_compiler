# Chunk Research: chunk_84a96ffd31fb_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 59531-62260

## Scope

This chunk is a generated-style AMD DCN 2.0.0 register shift/mask header segment. It contains preprocessor constants only: no functions, structs, storage objects, branches, loops, or executable statements.

The range starts mid-block at the final visible mask for `AZSTREAM4_OUTPUT_STREAM_DESCRIPTOR_FORMAT`, then covers the rest of the visible AZSTREAM4 descriptor pointer/alias fields, complete AZSTREAM5-7 output stream descriptor field masks, legacy VGA indexed register masks, Azalia F2 codec/endpoint masks, Azalia descriptor and sink-info masks, CRC result masks, input-endpoint F2 codec masks, Azalia root/function masks, AZF0 stream latency/FIFO masks for streams 0-15, all visible AZF0 endpoint0 masks, and the beginning of AZF0 endpoint1 converter masks through `AZF0ENDPOINT1_AZALIA_F0_CODEC_CONVERTER_GTC_COUNTER_DELTA_MIN`.

## API Surface

The exported API is the macro namespace used by AMD display register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This line window defines 2,051 `#define` entries. The constants describe bit positions and masks for 8-bit indexed VGA registers and 32-bit Azalia/HD-audio display controller registers. Companion register addresses or indirect indices are not defined here; they are provided by `dcn_2_0_0_offset.h`.

Major visible groups:

- `AZSTREAM4-7_OUTPUT_STREAM_DESCRIPTOR_*`: stream reset/run, interrupt enables/status, FIFO ready/error, stream number, stripe/priority, current buffer position, cyclic buffer length, last valid index, FIFO size, audio format, BDL lower/upper pointers, and LPIB alias fields. AZSTREAM4 is partial; AZSTREAM5-7 are complete in this chunk.
- VGA indexed blocks `SEQ00-SEQ04`, `CRT00-CRT22`, `GRA00-GRA08`, and `ATTR00-ATTR14`: classic VGA sequencer, CRTC, graphics, and attribute fields such as reset, clocking, map enables, timing low/high bits, cursor fields, graphics modes, palette entries, overscan, panning, and color-select bits.
- `AZALIA_F2_CODEC_*` output codec/converter/pin blocks: converter format, channel/stream ID, digital converter channel-status bits, stripe/ramp/GTC controls, widget and pin capabilities, unsolicited response, pin sense, configuration defaults, speaker/channel allocation, down-mix/HBR/lipsync, audio descriptor payloads, multichannel controls, sink info, IEC 60958 channel-status overrides, LPIB snapshots, coding type, format change, wireless display identification, and remote keepalive.
- `AUDIO_DESCRIPTOR0-13` and `SINK_DESCRIPTION0-17`: audio descriptor capability byte fields and sink description data bytes, plus manufacturer/product/port IDs and sink description length.
- `AZALIA_INPUT_CRC*` and `AZALIA_CRC*`: full-width CRC result channel fields for input and output CRC result banks 0 and 1.
- `AZALIA_F2_CODEC_INPUT_*`: input converter format/channel/digital controls, input pin widget/unsolicited/pin-sense/configuration/channel-allocation/multichannel/HBR/LPIB/input-status/infoframe/channel-status fields, and input pin capability masks.
- `AZALIA_F2_CODEC_ROOT/FUNCTION_*`: root vendor/device/revision/subordinate node fields, function power state, subsystem ID response slices, converter synchronization, reset, group type, supported sizes/rates, stream formats, and power-state support.
- `AZF0STREAM0-15_AZALIA_*`: per-stream FIFO allocation, latency counter control, worst-case latency, cumulative latency, and cumulative request count fields.
- `AZF0ENDPOINT0_AZALIA_F0_*`: endpoint0 converter capabilities, converter format, stream/channel ID, digital converter, supported formats/rates, stripe/ramp/GTC controls and deltas, pin capabilities, unsolicited/pin-sense/widget control, channel/speaker mapping, descriptors 0-13, multichannel enable banks, lipsync/HBR, sink info, hot-plug audio control, forced unsolicited response, configuration defaults, multichannel mode, IEC 60958 overrides, association/digital-output/LPIB/coding/format/wireless/keepalive fields, and audio enable/disable/format-change interrupt status.
- `AZF0ENDPOINT1_AZALIA_F0_*`: endpoint1 converter capability/control subset through `GTC_COUNTER_DELTA_MIN`; its pin parameter/control blocks are outside this chunk.

## Control Flow

There is no software control flow in this header chunk. Runtime control flow exists in consumers that include the offset and mask headers, then use `REG_*` or `IX_REG_*` helpers to read, modify, and write registers.

The implied programming pattern is:

1. Choose the direct MMIO register or an indirect index/data register pair from `dcn_2_0_0_offset.h`.
2. Choose the matching register index, for example `mmAZSTREAM5_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`, `ixSEQ00`, `ixAZALIA_F2_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`, `ixAZF0STREAM0_AZALIA_FIFO_SIZE_CONTROL`, or `ixAZF0ENDPOINT0_AZALIA_F0_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`.
3. Use the field's `__SHIFT` and `_MASK` constants to pack or extract the value.
4. Issue the actual direct or indirect register access through AMDGPU/DC register helper code.

For stream descriptors, the hardware flow represented by the fields is setup of audio DMA stream state, format, buffer position, and descriptor-list base addresses. For Azalia endpoint blocks, the flow is HDMI/DP display-audio codec enumeration and programming: advertise capabilities, bind streams and channels, program IEC/channel-status fields, expose sink/audio descriptors, handle hot-plug and unsolicited responses, and snapshot/report LPIB and timing state. For VGA blocks, the flow is classic indexed VGA register programming and decode/timing state preservation.

## State And Side Effects

The macros create no runtime state and have no direct side effects. They expand into integer constants in the preprocessor namespace.

When used by driver code, the fields refer to hardware state including:

- Stream control/status bits, interrupt enables, error/completion status, FIFO readiness, stream numbers, format parameters, buffer lengths, link positions, and BDL base addresses.
- VGA sequencer, CRT timing, cursor, palette, graphics decode, panning, and attribute controller state.
- Azalia converter audio format, channel/stream mapping, digital converter flags, channel status, keepalive, stripe/ramp/GTC presentation-time embedding, and GTC delta counters.
- Pin and widget capability reporting, HDMI/DP capability flags, presence/pin sense, unsolicited response tags, connection/configuration defaults, hot-plug audio enablement, and forced response payloads.
- Audio descriptors, sink IDs, port IDs, sink description bytes, speaker/channel allocation, down-mix information, HBR/lipsync support, multichannel enable/mute/channel-ID lanes, LPIB snapshots, wrap counts, coding type, format-change responses, wireless display identification, remote keepalive, and audio enable/disable/format-change interrupt status.
- Per-stream latency and FIFO instrumentation for AZF0 streams 0-15.

Many masks are full-width `0xFFFFFFFFL` values, while others are narrow subfields inside a shared register. Consumers must preserve unrelated bits during read-modify-write operations unless the hardware register is explicitly written as a full value.

## Dependencies

This header segment depends on matching register address and indirect-index definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`. Examples visible there include direct `mmAZSTREAM5_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS` and indirect `ixSEQ00`, `ixAZALIA_F2_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`, `ixAZF0STREAM0_AZALIA_FIFO_SIZE_CONTROL`, and `ixAZF0ENDPOINT0_AZALIA_F0_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`.

Runtime consumers include DCN 2.0 display and GPU code that includes both `dcn_2_0_0_offset.h` and `dcn_2_0_0_sh_mask.h`, such as DC clock-manager, resource, GPIO, IRQ, DMUB, and GMC paths. Field packing/extraction is mediated by AMD display register helper macros in `sources/linux/drivers/gpu/drm/amd/display/dc/inc/reg_helper.h`, including direct `REG_*` helpers and indirect `IX_REG_*` helpers.

The semantic source of truth for valid enumerated values, access permissions, reset values, write-one-to-clear behavior, and ordering requirements is not encoded in this chunk. Some related enum value headers exist elsewhere in the AMDGPU tree for later ASIC families, but this generated mask file only provides bit layout.

## Risks And Invariants

- Boundary incompleteness: line 59531 starts after most of `AZSTREAM4_OUTPUT_STREAM_DESCRIPTOR_FORMAT`; earlier AZSTREAM4 format shifts/masks are outside this chunk.
- Boundary incompleteness: line 62260 ends before `AZF0ENDPOINT1_AZALIA_F0_CODEC_CONVERTER_GTC_COUNTER_DELTA_MAX` and before endpoint1 pin parameter/control fields.
- Generated-header fragility: any incorrect shift or mask compiles cleanly but can silently corrupt hardware programming.
- Shift/mask pairing is mandatory. A field's `__SHIFT` must be used with the same register and field's `_MASK`; repeated endpoint, stream, descriptor, and VGA names make copy/paste mixups plausible.
- Repeated blocks are intentional. AZSTREAM5-7 mirror each other, AZF0STREAM0-15 share the same latency/FIFO shape, audio descriptors 0-13 share layouts, sink descriptions 0-17 share byte fields, and CRC channel banks share full-width masks.
- Some aliases intentionally share bit positions and masks, such as `STREAM_TYPE` and `STREAM_TYPE_R`, or status/enable-style fields across similar interrupt registers. Identical values are not necessarily duplicates to remove.
- High-bit masks such as `0x80000000L`, full-width masks, and `L` suffix constants rely on 32-bit register semantics; consumers should avoid signedness surprises when values are promoted in C expressions.
- This header does not encode read-only, write-only, volatile, write-one-to-clear, lock, polling, clock/power-domain, or hardware sequencing constraints.
- Direct MMIO stream descriptor fields and indirect Azalia/VGA fields are mixed in one header segment; consumers must use the correct access path for the register family.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the start of AZSTREAM4, including its control/status, position, length, FIFO, and most format field definitions.
- Next chunk is needed for the rest of AZF0 endpoint1, beginning with `AZF0ENDPOINT1_AZALIA_F0_CODEC_CONVERTER_GTC_COUNTER_DELTA_MAX` and then endpoint1 pin parameter/control blocks.
- File-level include guards, generated-file provenance, and earlier/later address-block ordering require surrounding chunks.
- `dcn_2_0_0_offset.h` is required to map these field definitions to MMIO addresses or indirect indices.
- Register helper definitions and runtime call sites outside this source range are required to determine which fields are actively used on DCN 2.0 hardware and which status bits require explicit acknowledgement, polling, or preserved writes.
