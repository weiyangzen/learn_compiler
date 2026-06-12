# Chunk Research: chunk_73e3018ce1f8_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 64630-66949

## Scope

This chunk is a generated-style register field header slice for AMD DCN 2.0 Azalia/HDA audio hardware. It contains only preprocessor `#define` constants for register bit shifts and bit masks. There are no C functions, types, global variables, or executable statements in this range.

The range starts in the middle of the `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` definitions and ends in the middle of `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE_FORCE`. The visible blocks cover the tail of output endpoint 5, complete output endpoint 6 and 7 register-field definitions, complete input endpoints 0 through 2, and the beginning of input endpoint 3.

## APIs And Data Defined

The "API" exposed by this chunk is a set of C preprocessor symbols whose names encode hardware register blocks and fields:

- `AZF0ENDPOINT5_*`: tail of output endpoint 5 pin-control fields, including lipsync, HBR, sink info, hot-plug control, unsolicited response force, configuration default, multichannel enable, IEC 60958 channel-status override fields, LPIB snapshots, coding type, format changed, wireless display identification, remote keepalive, and audio interrupt status fields.
- `AZF0ENDPOINT6_*` and `AZF0ENDPOINT7_*`: complete repeated output endpoint schemas for converter parameters, converter controls, GTC embedding/counter deltas, pin capabilities, unsolicited responses, pin sense, output enable, speaker/channel allocation, audio descriptor registers 0-13, multichannel registers, sink information, hot-plug control, configuration default, channel-status overrides, LPIB snapshots, format status, remote keepalive, and enable/interrupt status.
- `AZF0INPUTENDPOINT0_*`, `AZF0INPUTENDPOINT1_*`, and `AZF0INPUTENDPOINT2_*`: complete repeated input endpoint schemas for input converter capabilities/control, stream formats, input pin capabilities, unsolicited response, input pin sense, input enable, multichannel maps for channels 0-7, HBR response, channel allocation, hot-plug control, forced unsolicited response, configuration default, LPIB snapshots, input status control, and audio infoframe fields.
- `AZF0INPUTENDPOINT3_*`: beginning of the same input endpoint schema through the first field of `CODEC_INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE_FORCE`.

Each register field generally has a pair of constants:

- `...__FIELD__SHIFT`, giving the right-shift amount for the field within a 32-bit register value.
- `...__FIELD_MASK`, giving the field mask as an `L`-suffixed hexadecimal literal.

The masks are 32-bit register masks, even when represented as C `long` literals. Full-register fields use `0xFFFFFFFFL`; high-bit flags use masks such as `0x80000000L`.

## Control Flow

There is no runtime control flow in this chunk. All lines are comments or `#define` directives consumed at compile time.

The implied control flow is in external register-access code: drivers include this header, read or write MMIO/indirect Azalia registers, then apply these `_MASK` and `_SHIFT` constants to compose, extract, or test specific fields. Typical consumers use these definitions with AMD register helper macros to update fields such as audio enable, HBR enable, channel allocation, unsolicited response flags, stream format, LPIB snapshots, or infoframe validity.

## State And Data Effects

This chunk mutates no runtime state by itself. The constants describe mutable hardware state owned by the DCN Azalia audio block:

- Converter state: audio widget capability bits, sample format fields, channel/stream IDs, digital converter status bits, supported stream formats and size/rate capabilities, stripe control, ramp rate, and GTC presentation-time embedding metadata.
- Output pin state: pin capabilities, unsolicited-response tag/enable, pin sense, output enable, HDMI/DP speaker and channel allocation, audio descriptor payload fields, multichannel enable/mute/channel-id maps, sink identity and description bytes, hot-plug clock/audio-enable state, configuration default, IEC 60958 channel-status override fields, LPIB snapshots, codec coding type, format-change status, and endpoint audio enable/interrupt status.
- Input pin state: input converter format/status, input pin capabilities, input presence/impedance sense, input enable, input multichannel mapping, HBR/channel allocation, hot-plug state, forced unsolicited response payload, configuration default, LPIB snapshots, input activity/layout status, and audio infoframe fields.

The constants themselves have no storage. Their correctness affects register programming and decoding wherever this header is included.

## Dependencies

This chunk depends on surrounding generated register headers for complete register access:

- The companion address/offset header for `dcn_2_0_0` provides the actual register addresses or indices. This `_sh_mask` header only provides per-field shifts and masks.
- AMD DC/DM register helper code supplies the macros or inline functions that combine address constants with these `_SHIFT` and `_MASK` symbols.
- The names match hardware address blocks noted by comments such as `azf0endpoint6_endpointind`, `azf0endpoint7_endpointind`, and `azf0inputendpoint*_inputendpointind`.
- The field layouts reflect the DCN 2.0 Azalia/HDA hardware specification and HDA/HDMI/DP audio concepts such as pin widgets, stream IDs, channel allocation, IEC 60958 channel status, LPIB, and unsolicited responses.

The chunk has no local `#include`, conditional compilation, or macro metaprogramming dependencies visible in the requested range.

## Risks And Invariants

- The chunk boundaries are not syntactically meaningful module boundaries. Line 64630 starts after the beginning of endpoint 5 multichannel-enable definitions, and line 66949 stops before the rest of input endpoint 3 unsolicited-response-force definitions.
- Field names are highly repetitive across endpoints. A one-character endpoint-number or field-name mistake would compile but program the wrong hardware register field.
- Shift/mask pairs must stay aligned. For example, a field shifted by `0x1f` must pair with `0x80000000L`, nibble channel IDs use masks such as `0x000000F0L`, and full-register counters use `0xFFFFFFFFL`.
- Output endpoints and input endpoints use similar but not identical schemas. Output pin widget control exposes `OUT_ENABLE`, while input pin widget control exposes `IN_ENABLE`; output pin sense in this range lacks the input endpoint `PRESENCE_DETECT` bit visible in input pin sense fields.
- Endpoint repetitions should remain structurally identical where the hardware schema is repeated. Endpoint 6 and endpoint 7 output definitions appear to mirror the same field layout; input endpoints 0, 1, and 2 mirror one another, and input endpoint 3 begins the same pattern.
- Generated headers are brittle under manual edits. Reformatting is low risk, but changing literal values, removing suffixes, or reordering definitions can silently break register access.
- `0x80000000L` and `0xFFFFFFFFL` depend on consumers treating these as bit patterns for register values, not signed arithmetic values. Code should prefer unsigned register storage when applying masks.

## Unresolved Cross-Chunk References

- The beginning of `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` is before this chunk, so its complete shift list is not visible here.
- The remaining `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE_FORCE` mask definitions and later input endpoint 3 blocks continue after this chunk.
- Earlier endpoint blocks, likely endpoint 0-5 output definitions, are outside this range and are needed to confirm full endpoint symmetry.
- Later input endpoint blocks, if present, are outside this range and are needed to confirm all input endpoints share the same layout.
- Actual register addresses, indirect addressing mechanisms, and accessor macros are in companion headers/source files outside this chunk.
- Runtime behavior, ordering requirements, locking, and hardware side effects of using these fields are not visible in this header slice.
