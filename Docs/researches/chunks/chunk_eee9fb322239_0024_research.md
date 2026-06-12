# Chunk Research: chunk_eee9fb322239_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 57465-59966

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header segment for Azalia/HD-audio codec, stream, CRC, sink-info, and endpoint fields. It contains only preprocessor constants and register-name comments; there are no functions, structs, variables, branches, loops, or runtime statements.

The requested slice starts inside the global `AUDIO_DESCRIPTOR11` register definition, continues through sink information, input/output CRC result blocks, an input endpoint codec block, function/root codec fields, 16 stream latency/FIFO blocks, and full endpoint blocks for `AZF0ENDPOINT0` and `AZF0ENDPOINT1`. It then includes most of the `AZF0ENDPOINT2` block and ends after the first shift macro for `AZF0ENDPOINT2_AZALIA_F0_AUDIO_ENABLED_INT_STATUS`.

## APIs And Data Defined

The exported API is the standard generated register-bitfield macro namespace:

- `<REGISTER>__<FIELD>__SHIFT` gives a bitfield start bit.
- `<REGISTER>__<FIELD>_MASK` gives the field mask.

This line range contains 2,033 visible `#define` macros. Main groups are:

- Tail of global audio descriptor definitions: `AUDIO_DESCRIPTOR11` is partial at the slice start; `AUDIO_DESCRIPTOR12` and `AUDIO_DESCRIPTOR13` define max-channel, supported-frequency, descriptor-byte, and stereo-frequency fields.
- `azendpoint_sinkinfoind`: sink manufacturer/product IDs, sink description length, two 32-bit port IDs, and byte-wide `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17`.
- `azf0controller_azinputcrc0resultind`, `azf0controller_azinputcrc1resultind`, `azf0controller_azcrc0resultind`, and `azf0controller_azcrc1resultind`: 32-bit CRC result fields for channels 0-7 in input CRC banks and regular CRC banks.
- `azinputendpoint_f2codecind`: input-converter format, channel/stream ID, digital converter state, audio widget capabilities, supported size/rates, stream formats, input pin widget control, unsolicited response, pin sense, default configuration split registers, channel allocation, multichannel enable registers for channels 0-7, HBR, LPIB snapshot/value/timer, input status, infoframe, channel status low/high, and pin capabilities.
- `azroot_f2codecind`: vendor/device, revision, subordinate-node count, function power state, subsystem ID bytes, converter synchronization, reset, group type, supported size/rates, stream formats, and power state capabilities.
- `azf0stream0_streamind` through `azf0stream15_streamind`: each stream instance exposes FIFO size control, latency counter control, worst-case latency, cumulative latency, and cumulative request count fields.
- `azf0endpoint0_endpointind`, `azf0endpoint1_endpointind`, and most of `azf0endpoint2_endpointind`: repeated F0 output endpoint codec converter/pin fields. Each complete endpoint block covers converter widget capabilities, converter format, channel/stream ID, digital converter state, stream formats, size/rate capabilities, stripe control, ramp rate, pin widget/capability data, unsolicited response, pin sense, output enable, speaker/channel allocation, ACP data, audio descriptors 0-13, multichannel enable and enable2 maps, lipsync/HBR response, sink info bytes, hot-plug control, forced unsolicited response, default pin configuration, IEC 60958 channel-status override registers 0-8, association info, output status, LPIB snapshot/value/timer, coding type, format-changed state, wireless display identification, remote keepalive, audio enable status, audio enabled/disabled/format-changed interrupt status, and fine-grain clock-gating repeat disable. Endpoint 2 is incomplete at the end of this chunk.

Common field layouts include byte-packed description/infoframe fields, 4-bit nibbles for HDA pin configuration and channel identifiers, one-bit enable/status flags, 7-bit channel status `CC`, full 32-bit counters/status words, and repeated `FLAG`/`MASK`/`TYPE` interrupt triplets.

## Control Flow

There is no executable software control flow in this header slice. The file order is generated register order: address-block comment, register comment, shift macros, then mask macros for the same fields.

The implied external control flow is in driver code outside this file:

1. Select the DCN 4.1.0 register offset from the companion offset header.
2. Use these shift/mask constants with AMDGPU/DC register helpers to pack a write value, extract a read value, or perform a read-modify-write.
3. Follow hardware sequencing for Azalia codec setup, stream accounting, sink information publication, CRC capture, endpoint hot-plug/audio enable state, unsolicited responses, format-change notifications, and LPIB snapshot reads.

The sequencing itself is not represented here. For example, setting converter format, stream ID, pin output enable, multichannel maps, and hot-plug/audio-enable state likely has ordering requirements in the display audio driver or hardware specification, but this chunk only provides bit positions.

## State And Side Effects

The macros create no runtime state and have no side effects beyond defining preprocessor symbols.

When consumed by register access code, the constants describe mutable hardware or hardware-reported state:

- Sink identity/state: manufacturer ID, product ID, sink description length/text bytes, and port IDs.
- CRC state: per-channel input and output CRC result registers for two banks.
- Input endpoint state: audio sample format fields, stream/channel routing, digital converter flags, widget and pin capabilities, unsolicited response tag/enable bits, pin-sense data, HDA default configuration, channel allocation, multichannel enable/mute/channel IDs, HBR capability/enable, LPIB snapshot/control, input activity and infoframe status, and channel status words.
- Root/function state: power state, function reset, converter synchronization, subsystem ID bytes, subordinate node count, group type, stream format capability, power state capability, and size/rate capability.
- Stream state: FIFO sizes and latency/request counters for streams 0-15.
- Output endpoint state: converter/pin capabilities, output format/routing, digital converter control, stripe/ramp configuration, pin output enable, speaker/channel allocation, ACP packet fields, audio descriptors, multichannel maps, lipsync and HBR responses, sink information mirrors, hot-plug clock/audio flags, forced unsolicited responses, IEC 60958 channel-status overrides, association info, output-active status, LPIB state, coding type, format change reason/response, wireless display ID, remote keepalive, audio enable state, interrupt status masks/types, and endpoint clock-gating repeat disable.

Some fields are likely read-only status or capability fields, others are writable controls, and interrupt fields may include sticky or write-one-to-clear behavior. This header does not encode access permissions, reset values, legal enum encodings, polling rules, or clear semantics.

## Dependencies

This `_sh_mask` header is useful only with generated register address definitions, especially:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`

Runtime users also depend on AMDGPU display/audio register helper macros that combine an offset with `__SHIFT` and `_MASK` values. Semantic enum values are not in this DCN 4.1.0 file; related Azalia format enums are visible in other ASIC-family enum headers such as `navi10_enum.h`, `soc21_enum.h`, and `vega10_enum.h`, but their applicability to DCN 4.1.0 must be confirmed before reuse.

The authoritative semantic dependency is the DCN 4.1.0 hardware register database or specification. It is needed to determine access type, reset/default values, reserved encodings, interrupt clear behavior, and the safe programming order for codec, pin, stream, CRC, and endpoint state.

## Risks And Invariants

- The slice begins mid-register: `AUDIO_DESCRIPTOR11` has only the `DESCRIPTOR_BYTE_2` and `SUPPORTED_FREQUENCIES_STEREO` shift definitions plus all masks visible here. Its earlier shift fields and comment are in the previous chunk.
- The slice ends mid-register: `AZF0ENDPOINT2_AZALIA_F0_AUDIO_ENABLED_INT_STATUS` only includes `AUDIO_ENABLED_FLAG__SHIFT` here; the remaining shifts and masks are in the next chunk.
- Endpoint blocks are highly repetitive across endpoint 0, 1, and 2. Repetition is intentional instance data; deduplicating or renaming without preserving the endpoint number would target the wrong hardware instance.
- Stream blocks 0-15 have identical field layouts but unique macro prefixes. Consumers must keep stream index and register offset aligned.
- Many fields use full-width `0xFFFFFFFFL` masks for counters, CRC values, port IDs, association info, and status words. Treating these as signed or truncating them through narrower helper types would corrupt values.
- Interrupt status registers expose `*_FLAG`, `*_MASK`, and `*_TYPE` fields. The naming does not reveal whether flags are level, edge, sticky, write-one-to-clear, or masked before/after latching.
- Capability/status-looking fields such as `*_CAPABILITY`, `*_SUPPORTED_*`, `*_STATUS`, `*_OUTPUT_ACTIVE`, `*_PRESENCE_DETECT`, and CRC/counter fields should not be assumed writable just because masks are generated.
- Control fields such as `OUT_ENABLE`, `DIGEN`, `HBR_ENABLE`, `AUDIO_ENABLED`, forced unsolicited response, format-change ACK enable, clock-gating disable, remote keepalive enable, and multichannel enables likely affect live audio behavior and should be changed only under the display audio driver's ordering rules.
- HDA/IEC 60958 format fields have reserved encodings in related enum headers. The masks alone do not validate legal sample rates, bit depths, channel counts, or channel-status override values.

## Unresolved Cross-Chunk References

- Previous chunk context is required to reconstruct the full `AUDIO_DESCRIPTOR11` register and the earlier global `AUDIO_DESCRIPTOR*` sequence.
- Next chunk context is required to complete `AZF0ENDPOINT2_AZALIA_F0_AUDIO_ENABLED_INT_STATUS`, then continue endpoint 2 disabled/format-changed interrupt fields and the following `azf0endpoint3_endpointind` block.
- The companion `dcn_4_1_0_offset.h` file is required to map every macro group in this chunk to concrete register addresses.
- Driver sources outside this generated header are needed to identify which fields are actively programmed for DCN 4.1.0 display audio, which are only exposed for diagnostics, and which require polling, acknowledgements, or interrupt clearing.
- Hardware documentation or the original register database is needed to resolve reset values, access modes, legal enum values, and side effects for Azalia codec input/output endpoints, stream latency counters, CRC capture, sink info, hot-plug/audio enable state, and IEC 60958 channel-status overrides.
