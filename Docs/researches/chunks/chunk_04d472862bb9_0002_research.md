# Chunk Research: chunk_04d472862bb9_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 2229-4430

## Scope

This chunk is a data-only slice of the generated DCN 3.5 register shift/mask header. It contains Azalia/HDA display-audio endpoint bitfield constants under `AZF0ENDPOINT*` and `AZF0INPUTENDPOINT*` prefixes.

The requested range covers the tail of output endpoint 3, all visible output endpoints 4 through 7, all of input endpoint 0, and the opening `AUDIO_WIDGET_CAPABILITIES` shift fields for input endpoint 1. It contains no functions, structs, enums, inline helpers, executable code, include guards, or register offsets.

There are 2,202 visible `#define` lines in this range: 1,108 `__SHIFT` macros and 1,094 `_MASK` macros. The shift/mask count mismatch is caused by the chunk ending after the 14 shift definitions for `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, before the matching masks.

## APIs And Data Defined

- The public API is a macro set named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros define the bit position of a field inside an indexed Azalia codec register.
- `_MASK` macros define the already-positioned 32-bit field mask, usually with an `L` suffix.
- The visible prefixes are `AZF0ENDPOINT3`, `AZF0ENDPOINT4`, `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, `AZF0ENDPOINT7`, `AZF0INPUTENDPOINT0`, and `AZF0INPUTENDPOINT1`.

Major visible register groups:

- `AZF0ENDPOINT3`: continuation of the endpoint 3 output pin block. Visible definitions cover IEC 60958 channel-status overrides 3-8, pin association info, digital output status, LPIB snapshot/value/timer fields, coding type, format-change status and response fields, wireless display identification, remote keepalive, audio enable status, and enabled/disabled/format-changed interrupt status fields.
- `AZF0ENDPOINT4` through `AZF0ENDPOINT7`: four repeated output endpoint blocks. Each block includes converter widget capabilities, converter format, channel/stream ID, digital converter controls, stream-format and size/rate capabilities, stripe/ramp/GTC controls and counters, pin widget capabilities, pin capabilities, unsolicited response, pin sense, widget control, channel speaker allocation, audio descriptors 0-13, multichannel enable groups, lipsync and HBR response, sink info 0-8, hot-plug control, forced unsolicited response, configuration defaults, multichannel mode, IEC 60958 channel-status overrides 0-8, association info, digital output status, LPIB fields, coding type, format-change fields, wireless-display identification, remote keepalive, and audio interrupt status.
- `AZF0INPUTENDPOINT0`: complete input endpoint 0 definitions. The converter side includes input converter widget capabilities, converter format, channel/stream ID, digital converter controls, stream formats, and supported size/rates. The input pin side includes pin widget and capability fields, unsolicited response, input pin sense, input widget control, multichannel enable groups 0-7, HBR response, channel allocation, hot-plug control, forced unsolicited response, configuration defaults, LPIB fields, input status/control, and audio infoframe fields.
- `AZF0INPUTENDPOINT1`: partial start of input endpoint 1. Only the 14 shift definitions for input converter `AUDIO_WIDGET_CAPABILITIES` are in this chunk; masks and later input endpoint 1 fields continue after the range.

## Control Flow

There is no direct runtime control flow. This header contributes compile-time constants that later DCN 3.5 display code uses through register access helpers.

The typical consuming flow is:

1. DCN 3.5 code includes `dcn_3_5_0_offset.h` and `dcn_3_5_0_sh_mask.h`.
2. Register helper macros bind an Azalia indexed-register name to its `ixAZF0...` offset and bind fields to matching `__SHIFT` and `_MASK` constants.
3. MMIO or indexed-register helpers read, write, or update a hardware register field by combining the offset, mask, and shift.
4. Hardware behavior changes or status is decoded for display audio stream setup, endpoint pin control, hot-plug and unsolicited responses, channel allocation, HBR, LPIB snapshots, infoframes, and interrupt/status handling.

The chunk therefore affects control flow indirectly. A bad field macro can make otherwise valid runtime code branch on the wrong status bit, acknowledge the wrong interrupt, enable the wrong audio path, or program the wrong endpoint-local field.

## State And Data Effects

- The chunk has no mutable software state and performs no reads or writes by itself.
- Its constants describe hardware-visible state in AMD DCN 3.5 Azalia/HDA display-audio indexed registers.
- Consumer writes can affect converter format, stream and channel IDs, digital converter flags, channel-status override bytes, GTC embedding, pin widget enablement, channel speaker allocation, audio descriptor data, multichannel lane enables/mutes/channel IDs, hot-plug audio enablement, forced unsolicited response payloads, configuration defaults, remote keepalive, and interrupt masks.
- Consumer reads can observe pin sense, sink information, LPIB snapshots, GTC counter deltas, digital output status, format-change reasons/responses, audio enable status, interrupt flags/types, input activity, channel layout, and infoframe validity/data.
- Repeated endpoint blocks intentionally expose the same field layout under different endpoint prefixes. The endpoint prefix selects the hardware instance; the field suffix describes the register bit shape.
- Masks are pre-shifted. Callers must not treat values such as `0x0000FF00L` or `0x80000000L` as unshifted field widths.

## Dependencies

- Direct include consumers in this tree are:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c`
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`. It supplies the `ixAZF0...` indexed-register offsets and endpoint index/data register addresses corresponding to these shift/mask definitions.
- Consumers depend on AMD display register helper conventions that paste register and field names into exact `*_MASK` and `*__SHIFT` identifiers.
- The field semantics are the Azalia/HDA display-audio endpoint model: output and input codec endpoints, converter widgets, pin widgets, IEC 60958 channel status, HDMI/DP audio descriptors and infoframes, HBR audio, unsolicited responses, hot-plug state, and link-position buffer snapshots.
- Neighboring ASIC headers such as other `dcn_*_sh_mask.h` and older `dce_*_sh_mask.h` files carry similar Azalia layouts, but this file is the DCN 3.5 contract.

## Risks And Invariants

- Exact generated-register fidelity is the primary invariant. A numeric typo in a shift or mask can silently corrupt MMIO/indexed-register access while still compiling cleanly.
- Macro spelling is part of the ABI between generated headers and register helper macros. Endpoint number, register name, field name, double-underscore separator, and suffix must remain exact.
- Shift/mask pairs must agree. Single-bit high fields such as bit `0x1f` must pair with masks like `0x80000000L`; multi-bit fields must cover the correct width at the shifted position.
- Repeated endpoint blocks must remain instance-consistent. Accidentally copying an `AZF0ENDPOINT6` definition into the endpoint 7 block, or an input endpoint field into an output endpoint block, would target the wrong hardware endpoint.
- Some registers intentionally expose full-register masks such as `0xFFFFFFFFL`; others are sparse flags or packed nibble/byte fields. Width should be validated against the hardware register source, not inferred from neighboring fields.
- Status, interrupt, acknowledge, force, lock, and clear-like fields are side-effect sensitive in consumers. This header names bit positions but does not encode read-only, write-one-to-clear, or legal-value behavior.
- The chunk boundary is not a complete semantic unit. Endpoint 3 begins earlier in the file, and input endpoint 1 continues after this range.
- Manual edits are high risk unless regenerated from the authoritative register database and checked against `dcn_3_5_0_offset.h`.

## Unresolved Cross-Chunk References

- Earlier lines contain the beginning of output endpoint 3, including its converter blocks, pin capability/control blocks, audio descriptors, sink info, multichannel enable groups, multichannel mode, and channel-status overrides 0-2.
- Lines after 4430 contain the matching masks for `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` and the rest of input endpoint 1.
- The include guard, license/header comments, top-level Azalia controller registers, earlier endpoint definitions, later input endpoints, and closing `#endif` are outside this range.
- Absolute register addresses and indexed endpoint index/data registers are outside this chunk in `dcn_3_5_0_offset.h`.
- Runtime call sites that decide when to program or read these fields are outside this generated header; this chunk exposes the field API but not the policy for audio setup, hot-plug, interrupt handling, or stream routing.
