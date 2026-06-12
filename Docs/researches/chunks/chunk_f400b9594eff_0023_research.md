# Chunk Research: chunk_f400b9594eff_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 54370-56975

## Scope

This chunk is a generated AMD DCN 3.1.6 register shift/mask header slice. It contains C preprocessor constants and register/address-block comments only. There are no functions, structs, variables, runtime statements, loops, branches, or conditional compilation blocks in this range.

The range starts with the final visible mask for `DCHVM_RIOMMU_STAT0__HOSTVM_PREFETCH_DONE_MASK`, then covers display performance monitor debug fields, legacy VGA sequencer/CRT/graphics/attribute indexed registers, a broad set of Azalia/HDA F2 codec endpoint fields, audio descriptor and sink-info blocks, Azalia CRC result blocks, input endpoint and root codec fields, stream latency/debug blocks for streams 0-15, a complete `AZF0ENDPOINT0_*` endpoint block, and the beginning of `AZF0ENDPOINT1_*` through `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR2__SUPPORTED_FREQUENCIES_MASK`.

## APIs And Data Defined

The public surface is 2,058 `#define` constants. Macro names encode register block, register, field, and whether the value is a bit shift or bit mask:

- `_SHIFT` constants give the bit position used to pack or extract a hardware register field.
- `_MASK` constants give the field mask as an `L`-suffixed hexadecimal literal.
- Full-register fields use masks such as `0xFFFFFFFFL`; byte and nibble fields use lane masks such as `0x000000FFL`, `0x0000FF00L`, `0x00FF0000L`, or `0x0000000FL`; high-bit flags use values such as `0x80000000L`.

Major groups in this chunk:

- `dc_perfmon_dc_perfmondebugind`: `PERFMON_DEBUG_ID`, eight low/high performance counter pairs for clocks 0-7, counter event selectors, event start/stop enables, and per-clock/perf-counter off bits.
- `vga_vgaseqind`, `vga_vgacrtind`, `vga_vgagrphind`, and `vga_vgaattrind`: legacy VGA sequencer, CRT controller, graphics controller, and attribute controller fields. These include reset, dot clock/shift, map enable, font select, chain/odd-even mode, horizontal and vertical timing fields, cursor location/control, display pitch/start, line compare, underline, text skew, graphics set/reset, read/write mode, color compare, plane enable, DAC/palette attributes, overscan, pixel panning, and color select fields.
- `azendpoint_f2codecind`: output codec F2 converter and pin fields, including converter format, channel/stream ID, digital converter control, stripe control, ramp rate, GTC embedding, audio widget capabilities, supported rates/formats, pin connection/default configuration, speaker/channel allocation, ACP data, audio descriptor data, multichannel enables, lipsync, HBR, sink-info selectors, IEC 60958 channel-status override bytes, association info, digital output status, LPIB snapshot/counter fields, coding type, format-changed status, wireless display identification, remote keepalive, and pin capability parameters.
- `azendpoint_descriptorind`: `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`, each exposing max channels, supported frequencies, descriptor byte 2, and for descriptor 0 a stereo-frequency byte lane.
- `azendpoint_sinkinfoind`: manufacturer/product IDs, sink description length, port IDs, and `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17` byte lanes.
- `azf0controller_azinputcrc0resultind`, `azf0controller_azinputcrc1resultind`, `azf0controller_azcrc0resultind`, and `azf0controller_azcrc1resultind`: CRC result fields for channels 0-7 in each input/output CRC result block.
- `azinputendpoint_f2codecind`: input-side F2 converter/pin fields for converter format, stream/channel IDs, digital converter control, capabilities, rates/formats, input pin controls, multichannel input enables, HBR, LPIB snapshot/counter fields, input status control, infoframe fields, channel status low/high, and input pin capability parameters.
- `azroot_f2codecind`: root/function codec parameters and controls, including vendor/device ID, revision, subordinate node counts, function power state, subsystem ID bytes, converter synchronization, reset, group type, supported rates/formats, and power states.
- `azf0stream0_streamind` through `azf0stream15_streamind`: repeated stream debug fields for FIFO size, latency counter control, worst-case latency, cumulative latency, cumulative request count, and stream debug selection.
- `azf0endpoint0_endpointind`: full endpoint 0 F0 codec converter/pin schema, including converter debug/capabilities, format, stream/channel ID, digital converter controls, supported formats/rates, stripe/ramp/GTC fields, pin capabilities, unsolicited response, pin sense, output enable, channel/speaker allocation, ACP data, audio descriptors 0-13, multichannel controls, lipsync, HBR, sink info, hot-plug control, forced unsolicited response, default configuration, channel-status overrides, association info, digital output status, LPIB, coding type, format-change, wireless display ID, remote keepalive, audio enable status, and audio enable/disable/format-change interrupt status fields.
- `azf0endpoint1_endpointind`: beginning of the same F0 endpoint schema for endpoint 1, from converter pin debug through the visible part of audio descriptor 2.

## Control Flow

There is no executable control flow in this header range. The only structure is textual: address-block comments group register families, register comments introduce a register, and subsequent macro definitions enumerate field positions and masks.

The implied external control flow is in AMD display/audio code that includes this header with the matching register offset header, selects an indexed block or MMIO register, reads or writes a 32-bit value, then uses these `_SHIFT` and `_MASK` constants to compose or decode fields. This chunk does not include the accessor macros, indirect-index selection sequence, polling loops, interrupt handlers, or register write ordering.

## State And Data Effects

This chunk allocates no storage and directly mutates no software or hardware state. The macros describe hardware-visible state that consumers may read or program elsewhere:

- Display debug/performance state: per-clock performance counters, event selectors, and counter-disable bits.
- VGA compatibility state: text/graphics mode programming fields, timing fields, cursor fields, display start/pitch fields, palette/attribute fields, and plane/color selection fields.
- Azalia/HDA output state: converter audio format, stream/channel binding, digital converter status/control bits, supported format/rate capability registers, pin presence/capability data, HDMI/DP speaker/channel allocation, ACP and audio descriptor payloads, sink identification bytes, hot-plug/audio enable state, channel-status override bytes, LPIB snapshot counters, coding type, wireless-display ID, keepalive, and endpoint interrupt status.
- Azalia/HDA input state: input converter format and stream binding, input pin status, multichannel input enables, HBR, infoframe fields, channel status, and input capability data.
- Azalia controller diagnostics: CRC results for input and output channel groups, FIFO sizing, latency counters, cumulative request/latency counters, and per-stream debug fields.

Any runtime effects, synchronization requirements, or hardware side effects occur in consumers that use these constants for register operations, not in this file slice itself.

## Dependencies

This chunk depends on generated naming and value consistency across the DCN 3.1.6 ASIC register headers:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h` is the companion address/offset source; this `_sh_mask` file supplies only bit positions and masks.
- AMD DC/DM register helper macros are expected to combine address constants from offset headers with `_SHIFT`/`_MASK` constants from this header.
- Address-block comments such as `azendpoint_f2codecind`, `azf0streamN_streamind`, and `azf0endpointN_endpointind` imply indirect register spaces, but the selector/index mechanism is outside the chunk.
- The field layouts reflect external hardware/interface contracts: VGA indexed registers, HDA/Azalia codec verbs/registers, HDMI/DisplayPort audio metadata, ACP packets, IEC 60958 channel status, LPIB counters, and DCN stream/endpoint diagnostics.

No local includes or helper definitions are visible in this chunk.

## Risks And Invariants

- The range starts mid-register: only `DCHVM_RIOMMU_STAT0__HOSTVM_PREFETCH_DONE_MASK` is visible for `DCHVM_RIOMMU_STAT0`; its matching shift and peer fields are before this chunk.
- The range ends mid-register group: `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR2` is missing its trailing `DESCRIPTOR_BYTE_2_MASK` inside this range, and later endpoint 1 registers continue after the chunk.
- Shift/mask pairs must remain aligned. A mismatch can compile cleanly while producing incorrect MMIO bit updates.
- Repeated schemas are vulnerable to copy or generation errors in endpoint/stream numbers. `azf0stream0` through `azf0stream15` and `AZF0ENDPOINT0`/`AZF0ENDPOINT1` have near-identical field shapes, so a wrong digit in a consumer macro name would target the wrong logical stream or endpoint.
- Masks with bit 31 set, especially `0x80000000L` and full-register `0xFFFFFFFFL`, should be treated as unsigned 32-bit hardware bit patterns by consumers; signed arithmetic assumptions would be risky on platforms where `long` width/sign behavior matters.
- Some macro names contain repeated suffix words by convention, such as `...__AUDIO_ENABLED_MASK_MASK`, where the field is named `AUDIO_ENABLED_MASK` and the macro suffix is also `_MASK`. Consumers and scripts should parse from the final `__FIELD_...` boundary rather than assuming a single `MASK` token.
- The VGA and HDA/Azalia constants are hardware contract values. Manual edits to names, literal suffixes, masks, shifts, or ordering can silently break register programming while preserving C syntax.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the full `DCHVM_RIOMMU_STAT0` definition and the preceding DCHVM address block.
- Later chunk context is needed for the rest of `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR2`, descriptors 3-13, and the remaining endpoint 1 pin, sink, multichannel, LPIB, format, keepalive, audio-enable, and interrupt fields.
- The matching offset/index constants are outside this chunk, so exact register addresses and indirect indices are unresolved here.
- Runtime users of these macros, including register accessor APIs, locking, sequencing, interrupt handling, polling, and hardware workarounds, are not visible in this generated header slice.
