# Chunk Research: chunk_7a5cc0359c02_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 51921-54290

## Scope

This chunk is part of a generated AMD DCN 2.1 register shift/mask header. It contains only preprocessor constants for Azalia F0 audio endpoint register fields: no functions, structs, storage, branches, or runtime logic.

The range begins inside the `AZF0ENDPOINT3_AZALIA_F0_CODEC_CONVERTER_CONTROL_DIGITAL_CONVERTER` field group, after several shift definitions and early masks from the previous chunk. It then completes the remainder of endpoint 3, contains full `azf0endpoint4_endpointind`, `azf0endpoint5_endpointind`, and `azf0endpoint6_endpointind` address-block macro families, and starts `azf0endpoint7_endpointind` through the first lines of `AUDIO_DESCRIPTOR10`.

## APIs and Macro Surface

The exposed API is a generated macro namespace of register field constants. Each field is represented by one or both of these forms:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The endpoint 3 section visible here covers the tail of converter digital control plus the rest of that endpoint's converter, pin, sink, multichannel, channel-status override, LPIB, status, and interrupt field definitions. Because the chunk starts mid-group, endpoint 3's `DIGITAL_CONVERTER` shift macros and the first masks are outside this range.

Endpoints 4, 5, and 6 are complete repeated output endpoint blocks. For each endpoint, the chunk defines field shifts and masks for:

- Converter widget capabilities, format programming, stream/channel IDs, digital converter flags, stream format capabilities, sample-size/rate capabilities, stripe control, ramp rate, and GTC embedding/counter delta registers.
- Pin widget capabilities and pin capabilities, including digital, power-control, connection-list, HDMI/DP, jack/presence-related, and EAPD fields.
- Pin controls for unsolicited responses, pin sense, output enable, speaker/channel allocation, HDMI/DP connection flags, LFE/level/downmix fields, and HBR/lipsync response fields.
- Audio descriptors 0 through 13, with fields for `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, `DESCRIPTOR_BYTE_2`, and for descriptor 0 also `SUPPORTED_FREQUENCIES_STEREO`.
- Multichannel enable registers for channel pairs 01, 23, 45, and 67, including enable, mute, and channel-id fields. The second multichannel enable register repeats the same layout with `MULTICHANNEL*_ENABLE2`, `MUTE2`, and `CHANNEL_ID2` fields.
- Sink information registers `SINK_INFO0` through `SINK_INFO8`, covering manufacturer/product IDs, device ID bytes, port ID bytes, sink description bytes, and connection list length.
- Hot-plug/audio-enabled control, unsolicited response forcing, configuration default topology fields, multichannel mode, codec channel-status override registers 0 through 8, pin association, digital output status, LPIB snapshot control/value/timer, coding type, format-change response/interrupt fields, wireless display identification, remote keepalive, audio enable status, and audio enabled/disabled/format-changed interrupt status.

The endpoint 7 section starts at line 54032 and follows the same generated layout as endpoints 4-6, but this chunk only includes it from converter widget capabilities through the beginning of `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10`. The remaining descriptor 10 masks and later endpoint 7 groups are outside this chunk.

## Control Flow

There is no executable control flow in the chunk. The only ordering is generated declaration order:

1. Finish the visible tail of `AZF0ENDPOINT3`.
2. Emit complete endpoint blocks for `AZF0ENDPOINT4`, `AZF0ENDPOINT5`, and `AZF0ENDPOINT6`.
3. Emit the beginning of `AZF0ENDPOINT7` up to a partial audio descriptor group.

Runtime behavior is supplied by downstream AMDGPU/DCN register access code. That code can combine these masks and shifts with MMIO or indexed-register values to encode writes, decode reads, acknowledge interrupt fields, or inspect hardware status. This header performs none of those operations itself.

## State and Data Model

The chunk models hardware register state as 32-bit bitfields. The constants identify where each hardware field lives within a register value. Important state categories visible in this range include:

- Audio stream format state: channel count, bits per sample, sample base divisor/multiple/rate, stream type, stream ID, and channel ID.
- Digital audio converter state: digital enable, validity/configuration, preemphasis/copy/non-audio/professional flags, category code, keepalive, stream format support, supported sample rates, supported bit depths, stripe capability, ramp rate, and GTC presentation-time embedding/counter deltas.
- Pin/output state: widget capabilities, pin capabilities, output enable, pin sense, unsolicited response tag/enable/force, HDMI/DP connection flags, hot-plug/audio-enabled flags, speaker and channel allocation, audio descriptors, high bit-rate support, lipsync values, and default configuration topology.
- Multichannel routing state: enable/mute/channel ID fields for channel pairs 01, 23, 45, and 67, with both primary and secondary enable registers.
- Sink identity and topology state: manufacturer ID, product ID, device ID bytes, port ID bytes, sink description bytes, and connection-list length.
- Position/status/interrupt state: LPIB snapshot control and values, coding type, format-change response and acknowledgements, wireless display identification, remote keepalive, audio enable state, and audio enabled/disabled/format changed interrupt flags/masks/types.

Most fields use one-bit or small contiguous masks. Several full-register fields use `0xFFFFFFFFL`, including stream formats, GTC counter deltas, LPIB, timer snapshots, and some sink-identification byte groups.

## Dependencies

- The corresponding generated DCN 2.1 address/offset headers are required to map these register names to actual hardware addresses or endpoint index spaces. This chunk only defines field layout.
- Downstream AMDGPU display/audio code must use register access helpers that apply the masks and shifts consistently. These macros do not provide read/modify/write helpers.
- The macro namespace depends on the broader generated header for prior endpoint definitions, the include guard, and adjacent partial register groups.
- Semantics depend on the DCN 2.1 Azalia/HD-audio hardware register specification. The field names expose intent, but the chunk does not define access permissions, reset values, side effects, or write-one-to-clear behavior.
- Repeated endpoint layout appears intentionally generated. Consumers may rely on endpoint-number substitution only if the corresponding address macros and hardware instances match this same DCN 2.1 contract.

## Risks

- Manual edits are high risk. A wrong shift or mask can silently corrupt audio hardware programming, sink capability decoding, interrupt handling, or stream/channel routing for only one endpoint.
- The repeated endpoint blocks are easy to misreview. Endpoints 4-6 should remain layout-identical where the hardware block is replicated, while endpoint 3 and endpoint 7 are partial only because of chunk boundaries.
- High-bit masks such as `0x80000000L`, `0xF0000000L`, and full-width `0xFFFFFFFFL` use an `L` suffix. This is conventional in generated AMD register headers, but downstream code should still use fixed-width unsigned register types to avoid signed-promotion surprises.
- Some fields are status, some are controls, and some may be write-one-to-clear interrupt bits. This chunk does not identify access mode, so callers must rely on hardware docs or existing register helper usage.
- The chunk starts and ends inside logical register groups. Treating it as self-contained would miss the beginning of endpoint 3's `DIGITAL_CONVERTER` group and the end of endpoint 7's `AUDIO_DESCRIPTOR10` group.

## Unresolved Cross-Chunk References

- The first part of `AZF0ENDPOINT3_AZALIA_F0_CODEC_CONVERTER_CONTROL_DIGITAL_CONVERTER` is in the previous chunk, including its comment header, all shift macros, and early masks such as `DIGEN`, `V`, `VCFG`, `PRE`, `COPY`, and `NON_AUDIO`.
- The remainder of `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10` and all later endpoint 7 groups are in the next chunk.
- The address definitions for `AZF0ENDPOINT3` through `AZF0ENDPOINT7` registers are not present in this shift/mask slice.
- Runtime users are not visible here, so this chunk cannot determine which macros are actively used by DCN audio setup, hot-plug handling, infoframe programming, or interrupt paths.
- The generator source or canonical register database is outside the chunk, so the masks cannot be independently verified against the ASIC specification from this range alone.
