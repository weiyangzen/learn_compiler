# Chunk Research: chunk_40acd262ad27_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 59325-61627

## Scope

This chunk is a generated AMD DCN 3.0.2 register shift/mask header slice for Azalia F0 audio endpoint bitfields. It contains only C preprocessor `#define` constants grouped under comment headers naming individual registers. There are no functions, structs, enums, inline helpers, or executable statements.

The visible range covers the tail of `AZF0ENDPOINT6`, all of `AZF0ENDPOINT7`, all of input endpoints `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT3`, and the start of `AZF0INPUTENDPOINT4`. The line range cuts into register groups at both ends: the `AZF0ENDPOINT6` converter capability and converter-format fields begin before this chunk, and `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT` continues one mask line after this chunk.

## APIs And Data Defined

- The public surface is a set of macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk contains 2,035 `#define` lines: 1,018 `__SHIFT` constants and 1,017 `_MASK` constants. The one missing mask is visible from the chunk boundary: `PORT_CONNECTIVITY__SHIFT` appears for `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT`, while its `PORT_CONNECTIVITY_MASK` is on line 61628 outside the requested range.
- Shift constants give the bit position of a hardware register field. Mask constants give the already-positioned bit mask, usually with an `L` suffix.
- The macros are data definitions used by token-pasting register helpers elsewhere in the AMD display driver. They are not callable APIs, but they form a compile-time ABI between generated ASIC headers and DCN 3.0.2 display/audio code.

Major visible register families:

- `AZF0ENDPOINT6_AZALIA_F0_CODEC_CONVERTER_*`: channel/stream ID, digital converter flags, supported stream formats, supported size/rates, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max.
- `AZF0ENDPOINT6_AZALIA_F0_CODEC_PIN_*`: pin widget and pin capability fields, unsolicited response control, pin sense, output widget enable, channel/speaker allocation, audio descriptors 0-13, multichannel enables, lipsync response, HBR response, sink-info words, hot-plug control, forced unsolicited response, configuration default, CS override registers, LPIB snapshots, coding type, format-change status, wireless display identification, remote keepalive, and audio enable/disable/format-change interrupt status.
- `AZF0ENDPOINT7_AZALIA_F0_*`: a complete output endpoint block with the same broad converter, pin, descriptor, sink-info, hot-plug, status, and interrupt-status shape as endpoint 6.
- `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT4`: input endpoint converter and input-pin fields. The fully visible input endpoints include audio widget capabilities, converter format/channel/digital converter controls, stream format and size/rate capabilities, input pin widget/capability fields, unsolicited response, input pin sense with `PRESENCE_DETECT`, `IN_ENABLE`, multichannel enable registers for channels 0-7, HBR response, channel allocation, hot-plug control, forced unsolicited response, configuration default, LPIB snapshot/LPIB/timer snapshot, input status control, and infoframe fields.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time and consumer-driven:

1. DCN 3.0.2 display code includes `dcn_3_0_2_sh_mask.h`, directly or through generated register-table headers.
2. Register access helpers paste register and field names into `__SHIFT` and `_MASK` macro names.
3. The caller uses the shift/mask pair to compose, extract, or update MMIO register fields.
4. Hardware effects occur only when consumers use these constants with the matching offset definitions from `dcn_3_0_2_offset.h`.

The repeated output and input endpoint blocks imply table-driven or macro-generated use in higher-level code: endpoints share field layouts, while the endpoint number is embedded in the macro prefix.

## State And Data Effects

- The header has no mutable state and performs no reads or writes.
- The defined constants describe hardware state layouts for Azalia audio endpoints: stream/channel assignment, digital-converter enable and status bits, audio stream format capabilities, pin capabilities, hot-plug state, unsolicited responses, infoframes, LPIB state, sink descriptors, and audio interrupt flags.
- Consumer writes using these fields can affect audio routing, enablement, HDMI/DP audio presentation, high bit-rate audio, channel allocation, sink metadata, clock gating, remote keepalive, and endpoint interrupt behavior.
- Consumer reads using these fields can decode audio enable status, format-change status, presence/pin sense, sink information, input activity, and interrupt flags.
- State consistency depends on using each field with the matching `AZF0ENDPOINT*` or `AZF0INPUTENDPOINT*` register offset. A correct mask paired with the wrong endpoint offset still targets the wrong hardware endpoint.

## Dependencies

- This header is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c`, which selects DCN 3.0.2 register definitions for the resource implementation.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`; it defines `ixAZF0ENDPOINT*` and `ixAZF0INPUTENDPOINT*` register offsets that correspond to these masks and shifts.
- The macros rely on standard C preprocessor semantics and are consumed by AMD display register macros/helpers that combine offsets, base indexes, masks, and shifts for MMIO read-modify-write operations.
- Neighbor ASIC headers such as `dcn_3_0_1_sh_mask.h`, `dcn_3_0_3_sh_mask.h`, and newer DCN variants define similar endpoint layouts. Those similarities are useful for comparison but are not substitutes for this DCN 3.0.2 generated contract.

## Risks

- Generated-header drift is the main risk. If any mask or shift diverges from the hardware register specification or from `dcn_3_0_2_offset.h`, callers may silently program or read the wrong bits.
- The endpoint blocks are highly repetitive, so copy-generation errors can be hard to spot by review. Endpoint number, input/output naming, and field direction (`OUT_ENABLE` versus `IN_ENABLE`) are especially important.
- Several fields occupy high bits, such as `AUDIO_ENABLED` at bit 31 and `DOWN_MIX_INHIBIT` at bit 31. Consumers must use unsigned-compatible arithmetic when composing values to avoid sign-extension surprises in intermediate expressions.
- Some masks cover full 32-bit registers, for example stream formats, GTC deltas, LPIB, timer snapshot, and some sink-info fields. Register update helpers must avoid treating these as narrow fields.
- The chunk ends mid-register: a tool that validates shift/mask parity using only this chunk would falsely report a missing `PORT_CONNECTIVITY_MASK`; it is present immediately after the requested range.

## Unresolved Cross-Chunk References

- Lines before 59325 contain the beginning of `AZF0ENDPOINT6`, including converter audio widget capabilities and converter format. This chunk cannot fully describe endpoint 6 without the preceding chunk.
- Line 61628 contains `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT__PORT_CONNECTIVITY_MASK`, completing the register started in this chunk.
- Lines after 61627 continue `AZF0INPUTENDPOINT4` with LPIB snapshot, LPIB, timer snapshot, input status control, and infoframe fields, and likely continue later input endpoint blocks.
- The semantic meaning of individual register fields is determined by the hardware specification and by consumers in AMD display/audio code; this generated header only exposes names, shifts, and masks.
