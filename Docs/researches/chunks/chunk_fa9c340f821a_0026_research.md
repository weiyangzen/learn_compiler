# Chunk Research: chunk_fa9c340f821a_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 62261-64629

## Scope

This chunk is part of a generated AMD DCN 2.0 register shift/mask header. It contains preprocessor constants only: each register-like comment is followed by `#define` symbols ending in `__SHIFT` and `MASK`. There are no C functions, data structures, branches, loops, or storage definitions in this range.

The visible range starts in the endpoint 1 Azalia F0 block at `AZF0ENDPOINT1_AZALIA_F0_CODEC_CONVERTER_GTC_COUNTER_DELTA_MAX` and continues through endpoint 1 pin/audio status fields. It then covers complete `addressBlock` sections for `azf0endpoint2_endpointind`, `azf0endpoint3_endpointind`, and `azf0endpoint4_endpointind`, and ends partway through `azf0endpoint5_endpointind` at the `MULTICHANNEL67_MUTE` shift field.

## APIs And Exported Surface

The exported API is a large set of macro names consumed by other AMD GPU/DCN display and audio code to build or decode register values. The naming contract is:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted field mask.
- Register groups are marked by comments such as `//AZF0ENDPOINT2_AZALIA_F0_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`.

Endpoint 1 coverage is partial. It starts after the earlier endpoint 1 converter fields and includes the converter GTC max delta, pin widget/capability controls, audio descriptors 0-13, multichannel enable/mode controls, IEC 60958 channel-status override fields, pin association/status/LPIB/coding/format/keepalive fields, and audio enable/disable/format-changed interrupt status fields.

Endpoints 2, 3, and 4 repeat the same endpoint-local macro pattern in full. Each includes converter capability/format/channel stream/digital converter/stream format/rate/stripe/ramp/GTC fields, pin capability/control fields, audio descriptors, multichannel controls, sink info description byte fields, hot plug and unsolicited response controls, IEC 60958 channel-status override fields, LPIB snapshot fields, coding type, format-changed, remote keepalive, and audio status/interrupt fields.

Endpoint 5 is partial in this chunk. It begins at `// addressBlock: azf0endpoint5_endpointind`, defines converter fields, pin capabilities, channel/speaker and audio descriptor fields 0-13, then stops inside `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` before the corresponding masks appear.

## Control Flow

There is no runtime control flow. The only flow is compile-time inclusion: downstream code includes this header and references these constants in register helper macros or direct bit operations. The intended usage pattern is to mask and shift values consistently for Azalia/HD-audio endpoint register programming.

The chunk itself is ordered by hardware address block, then by logical register. Within each register group, all shifts appear before masks. This ordering matters for readability and generated consistency but does not affect the C preprocessor because all macros become available after inclusion.

## State And Data Model

The header does not allocate or mutate state. It encodes hardware register layout as constants.

Field widths are represented by masks. Common patterns visible in this chunk include:

- Single-bit flags such as `DIGEN`, `AUDIO_ENABLE_STATUS`, `OUTPUT_ACTIVE`, and interrupt flags/masks.
- Nibble fields such as channel IDs, IEC 60958 fields, and configuration-default subfields.
- Byte fields for descriptor bytes, sink description bytes, coding type, and interrupt reason/response fields.
- Full 32-bit fields for GTC delta values, stream formats, association info, LPIB, and LPIB timer snapshots.

The repeated endpoint sections imply the same logical state model is instantiated per audio endpoint. Endpoint-specific prefixes are the only namespace separation.

## Dependencies And Integration

This chunk depends on the rest of `dcn_2_0_0_sh_mask.h` for surrounding endpoint definitions and on companion generated address/register headers for actual register offsets and register names. By itself it supplies only field shift/mask values.

Likely consumers are AMD DRM DCN audio/display code paths that program Azalia/HDMI/DP audio endpoint registers. The semantic dependencies visible in the names include:

- HDMI/DP audio pin capabilities and connection flags.
- HD-audio converter format fields: channels, sample size, sample rate divisor/multiple/base, stream type, channel ID, and stream ID.
- Digital converter control fields including validity, copy/professional/non-audio bits, channel count, and keepalive.
- IEC 60958 channel status override fields and override-enable flags.
- Hot-plug, unsolicited response, LPIB snapshot, format-changed, audio enabled/disabled, and remote keepalive status/interrupt fields.

The comment `addressBlock: azf0endpoint*_endpointind` is the visible bridge to the address-block organization in adjacent generated headers.

## Risks

The biggest risk is generated-data correctness. A wrong shift or mask compiles cleanly and can silently program the wrong hardware bits. The repetitive endpoint pattern lowers implementation complexity but increases copy/generation risk, especially where endpoint prefixes differ but field layouts should remain identical.

Partial chunk boundaries are a research and merge risk. Line 62261 begins after endpoint 1 converter GTC delta/min definitions, so endpoint 1 is not complete here. Line 64629 stops inside endpoint 5 `MULTICHANNEL_ENABLE`; the channel-id shift and all masks for that register continue after this chunk.

The macros use `L`-suffixed constants. Most masks fit in unsigned 32-bit values, but masks such as `0x80000000L`, `0xC0000000L`, `0xF0000000L`, and `0xFFFFFFFFL` can be sensitive to host C type width/sign rules if downstream code uses signed intermediates instead of the kernel's register helper conventions.

There is no local type checking tying a mask to its matching shift or register. Callers can mix endpoint prefixes or fields from different logical registers and still compile.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the beginning of `AZF0ENDPOINT1` and the converter fields immediately before `GTC_COUNTER_DELTA_MAX`.
- Next chunk is needed to complete `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE`, including `MULTICHANNEL67_CHANNEL_ID__SHIFT` and all mask macros, plus the remainder of endpoint 5.
- Whole-file merge should compare endpoint 1 through endpoint 5 repeated layouts against adjacent chunks to confirm no generated field is missing or inconsistent at chunk boundaries.
