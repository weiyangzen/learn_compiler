# Chunk Research: chunk_81365e24262c_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`  
Line range: 62232-64636

## Scope

This chunk is a generated DCE 12.0 register shift/mask header slice. It contains only preprocessor constants and register-group comments; there are no C functions, types, storage declarations, or executable statements.

The visible API surface is 2055 `#define` constants that describe bit shifts and bit masks for AMD DCE/Azalia audio, HDMI/DP audio descriptor and sink-info blocks, Azalia CRC result blocks, and the start of legacy VGA sequencer/CRTC indexed registers. Each field is represented by a paired `__SHIFT` and `_MASK` macro under a generated register-name prefix.

## APIs And Data Defined

- Continues the `AZF0INPUTENDPOINT3` input endpoint area that began before this chunk. The visible endpoint 3 portion covers input pin capabilities, unsolicited-response controls, pin sense, widget input enable, multichannel enable/mute/channel-id fields for channels 0-7, HBR enable/capability, channel allocation, hot-plug/audio enable state, forced unsolicited response payloads, configuration default fields, LPIB snapshot/state registers, input activity/status, and audio infoframe fields.
- Defines complete repeated input endpoint blocks for `AZF0INPUTENDPOINT4`, `AZF0INPUTENDPOINT5`, `AZF0INPUTENDPOINT6`, and `AZF0INPUTENDPOINT7` under address blocks `azf0inputendpoint4_inputendpointind` through `azf0inputendpoint7_inputendpointind`. These blocks expose converter capabilities, converter format, channel/stream identifiers, digital converter status/control, stream format and supported rate/bit-size parameters, then the same input pin capability/control/LPIB/infoframe surface as endpoint 3.
- Defines the `f2codecind` address block for `AZALIA_F2_CODEC_*` root/function/converter/pin and input-pin registers. This includes root vendor/device/revision/subordinate-node parameters; function power, subsystem, synchronization, reset, group type, supported size/rate, stream format, and power-state parameters; output converter format, stream/channel, digital converter, stripe, ramp-rate, GTC embedding, widget capabilities, supported sizes/rates, and stream formats; output pin controls for connection lists, widget control, unsolicited responses, pin sense, configuration defaults, speaker/channel allocation, downmix, audio descriptors, multichannel enables, lipsync, HBR, sink info indexing/data, channel-status overrides, association, digital output status, LPIB, coding type, format change, wireless-display identification, remote keepalive, pin capabilities, and connection-list length.
- Defines the `AZALIA_F2_CODEC_INPUT_*` side of `f2codecind`, including input converter format, stream/channel, digital converter, widget capabilities, supported sizes/rates and stream formats, input pin widget/unsolicited/pin-sense/configuration controls, channel allocation, per-channel multichannel enable/mute/channel-id controls, HBR, LPIB snapshot/LPIB/timer snapshot, input activity/status, infoframe fields, channel-status low/high dwords, and input pin capabilities.
- Defines `descriptorind` audio descriptor fields for `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`. Each descriptor exposes max channel count, supported frequency, supported bitrate, and audio format code fields.
- Defines `sinkinfoind` sink metadata fields: manufacturer ID, product ID, sink description length, port ID dwords, and byte-wide `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17`.
- Defines Azalia input and output CRC result blocks: `AZALIA_INPUT_CRC0_CHANNEL0-7`, `AZALIA_INPUT_CRC1_CHANNEL0-7`, `AZALIA_CRC0_CHANNEL0-7`, and `AZALIA_CRC1_CHANNEL0-7`. Each channel field is a full 32-bit CRC value.
- Defines the `vgaseqind` legacy VGA sequencer indexed register masks for `SEQ00` through `SEQ04`, covering sequencer reset bits, character clock/dot/shift modes, plane map enables, font-bank selection, 256K memory mode, odd/even mode, and chain mode.
- Begins the `vgacrtind` legacy VGA CRTC indexed register block and covers `CRT00` through `CRT17` within this chunk. The visible fields include horizontal/vertical total/display/blank/sync positions, skew bits, overflow bits for high vertical counters, row scan and byte pan, cursor start/end/disable/skew/location, display start, vertical interrupt control, pitch, underline/address-count modes, wrap/byte mode, and CRTC sync enable.

## Control Flow

There is no runtime control flow. The file is a declarative macro table used by later code to construct, mask, or decode register field values.

The only structural flow is the generated declaration order:

1. The chunk starts inside the endpoint 3 input-pin register family; its converter and earlier pin macros are in the previous chunk.
2. Endpoint 4 through endpoint 7 repeat the same generated converter and input-pin macro pattern.
3. The larger `f2codecind` block defines F2 codec root/function/converter/pin macro families.
4. Descriptor, sink-info, CRC, VGA sequencer, and VGA CRTC indexed blocks follow.
5. The chunk ends inside the VGA CRTC block at `CRT17`; later CRTC and graphics-controller indexed register macros continue in the next chunk.

Runtime code that consumes these macros usually follows a read-modify-write pattern outside this file: clear a field with `_MASK`, shift a value by `__SHIFT`, OR it into a register value, and write through the AMDGPU register accessors associated with the matching register-offset header.

## State And Data Effects

- This chunk has no mutable state and no direct side effects.
- The constants encode hardware-visible state layouts. Writing values based on these masks can affect Azalia/HD-audio converter operation, HDMI/DP audio channel mapping, unsolicited response generation, hot-plug audio state, LPIB snapshots, CRC capture/reporting, sink metadata reporting, and legacy VGA sequencer/CRTC behavior.
- Several fields represent status readback rather than ordinary configuration, such as input activity, pin sense presence/impedance, CRC channel values, LPIB/timer snapshots, digital output status, and format-change status.
- Some fields can trigger or gate behavior when written by consumers, including function reset, converter synchronization, unsolicited-response force bits, hot-plug audio enable, LPIB snapshot lock, format-change acknowledgement controls, and VGA reset/sync-control bits.
- Many macros are full-width `0xFFFFFFFFL` masks for data payloads such as LPIB, timer snapshots, CRC results, port IDs, and audio descriptor data. Consumers must treat those as complete register payloads rather than subfields.

## Dependencies

- This header depends on its generated include guard and the rest of `dce_12_0_sh_mask.h`; the visible range is not standalone because it starts in the middle of an address block and ends before the file finishes.
- The macros are paired with sibling generated register-offset headers for DCE 12.0. These shift/mask constants name fields, but the register addresses and access paths are defined elsewhere.
- Consumers are AMDGPU DRM display/audio code under `drivers/gpu/drm/amd`, especially code that programs DCE Azalia, HDMI/DP audio, sink audio descriptors, CRC diagnostics, and VGA indexed registers.
- Numeric encodings depend on the DCE 12.0 hardware register specification and generator output. The header itself provides no validation that masks match field widths or that repeated endpoint instances have identical layouts.
- The endpoint blocks depend conceptually on HD-audio codec verb/register semantics: converter format fields, stream/channel IDs, digital converter flags, pin widget capabilities, pin configuration defaults, HBR, channel allocation, LPIB, and unsolicited responses all mirror HD-audio/HDMI/DP audio concepts.

## Risks And Invariants

- Numeric stability is the primary invariant. Renaming, reordering, narrowing masks, changing suffixes, or normalizing repeated definitions would break source compatibility or program incorrect hardware fields.
- The chunk boundary at line 62232 starts in the middle of `AZF0INPUTENDPOINT3`; a merged report must combine this with the previous chunk to reconstruct the complete endpoint 3 converter/input-pin surface.
- The chunk boundary at line 64636 ends in the middle of `vgacrtind`; later CRTC registers and the following VGA graphics block are outside this slice.
- Endpoint 4-7 blocks are highly repetitive but are not aliases. Each endpoint has its own macro prefix, and consumers must use the macro family matching the endpoint/register address being accessed.
- Field names with similar concepts exist in different domains: for example `AZF0INPUTENDPOINT*_...INPUT_PIN_CONTROL_RESPONSE_HBR`, `AZALIA_F2_CODEC_PIN_CONTROL_HBR`, and `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_HBR`. Their masks may look alike, but they belong to different register namespaces.
- Some masks use byte-sized VGA legacy fields (`0xFFL`) while most Azalia fields are 32-bit register subfields. Width assumptions must be taken from the macro, not inferred from the block name.
- Several control/status fields use high-bit masks such as `0x80000000L` for presence, validity, or enable state. Signed integer handling in consumers would be risky if values are not kept in unsigned register-sized types.
- Generated macro names include long, mechanically constructed prefixes. Manual edits or formatter-driven wrapping could accidentally change token spelling, which is the actual API exported by this header.

## Unresolved Cross-Chunk References

- The preceding endpoint 3 converter definitions and the first part of the endpoint 3 input pin parameter block are outside this range.
- The register offset definitions corresponding to these shift/mask macros are outside this file slice, so the exact MMIO/indexed access path for each register cannot be proven from this chunk alone.
- The runtime users that decide when to program endpoint 4-7, F2 codec controls, audio descriptors, sink info, CRC blocks, and VGA registers are not visible here.
- The hardware generator metadata and DCE 12.0 register specification that justify each mask and shift are not included in the chunk.
- The remainder of `vgacrtind`, subsequent VGA indexed blocks, and the file terminator are in later chunks.
